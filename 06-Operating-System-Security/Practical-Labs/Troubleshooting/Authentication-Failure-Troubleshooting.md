---
title: Authentication Failure Troubleshooting
aliases:
  - Login Failure Lab
  - Authentication Diagnostics Exercise
tags:
  - operating-system-security
  - troubleshooting
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Authentication Failure Troubleshooting

> [!info]+ Key idea
>
> A failed login is a chain of checks: account state, credential, policy, service, and client configuration. In this lab you create controlled failures on Linux and Windows, read the logs each produces, and fix the actual cause instead of resetting a password by guesswork.

## Title and Objective

This lab is titled "Diagnosing authentication failures". Its objective is to teach a layered method. You will lock or misconfigure a lab account, attempt authentication, collect evidence from logs and status commands, and restore access with the smallest change.

By the end of this lab you will be able to:

1. Distinguish account, credential, policy, and service causes of login failure.
2. Read Linux authentication logs and SSH client diagnostics.
3. Interpret Windows Event IDs 4624 and 4625.
4. Use account status commands such as `passwd -S`, `faillock`, and `net user`.
5. Avoid common mistakes such as resetting a password when the account is locked.

The theory behind this lab is in [[PAM-Authentication-OS]], [[Linux-Password-Storage]], [[Windows-Authentication-Architecture]], and [[Windows-Event-Logs-OS]].

## Difficulty

Intermediate. The failures are safe in VMs, but the number of possible causes is large.

## Learning Outcomes

After this lab you can follow a structured authentication diagnostic path on both platforms, read the relevant log entries, identify lockout versus credential versus service failure, and document the fix and its evidence.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- Ability to run `sudo` on Linux and elevated PowerShell on Windows.
- Completion of [[Event-Log-Analysis-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `passwd -S`, `chage -l` | Show account and password status |
| Linux | `faillock` | Show failed attempt counts |
| Linux | `journalctl`, `/var/log/auth.log` | Read authentication events |
| Linux | `ssh -vvv` | Show client-side SSH negotiation |
| Windows | `net user`, `Get-LocalUser` | Show account state and lockout |
| Windows | `Get-WinEvent` | Read 4624 and 4625 events |

All tools are native to the respective VMs.

## Lab Environment

> [!warning+] Lab accounts only
>
> Take a snapshot named `authfix-clean` on each VM. Do not lock or disable your only administrative account, and do not test against external authentication services. Use only accounts created for this lab. All output shown is illustrative and was not generated in the writing environment; account names and event values will differ.

Create an account named `authlabuser` in each VM and confirm you can sign in before creating a failure.

## Initial Configuration

Prepare the Linux account and confirm status:

```bash
# Purpose: create the lab account and record its initial state.
sudo useradd -m -s /bin/bash authlabuser
sudo passwd authlabuser
passwd -S authlabuser
chage -l authlabuser
systemctl is-active ssh
```

Prepare the Windows account:

```powershell
# Purpose: create the lab account and record its initial state.
New-LocalUser -Name 'AuthLabUser' -Password (ConvertTo-SecureString 'Lab-Only-Password-123' -AsPlainText -Force) -PasswordNeverExpires
Get-LocalUser -Name AuthLabUser | Select-Object Name, Enabled, LockedOut
net accounts
```

## Safety Requirements

- Use lab accounts only and keep an administrative session open.
- Do not test against domain controllers or external identity providers.
- Do not leave an account locked at the end of the lab.
- Do not record real passwords in the report.
- Treat all sample output and event values as illustrative.

## Step-by-Step Procedure

1. On Linux, change the lab account password to a new value and attempt SSH with the old password.
2. Capture `ssh -vvv` output and identify the point where authentication fails.
3. Read the corresponding lines in `journalctl -u ssh` or `/var/log/auth.log`.
4. On Linux, create a lockout scenario with `faillock` if pam_faillock is configured, then read `faillock --user authlabuser`.
5. Restore the account with the correct password or `faillock --reset` and confirm login succeeds.
6. On Windows, attempt logon with a wrong password and record Event ID 4625.
7. Interpret the failure status and substatus fields and explain what they mean.
8. Lock the lab account with `net user AuthLabUser /lockout:1` only after confirming you have another admin session, then observe the failure reason.
9. Unlock the account and confirm a successful Event ID 4624.
10. Write a decision table mapping symptoms to causes.

## Commands and Scripts

Linux diagnostics:

```bash
# Purpose: show account status and password ageing.
passwd -S authlabuser
chage -l authlabuser

# Purpose: attempt SSH with verbose client output.
ssh -vvv -o BatchMode=yes authlabuser@127.0.0.1 2> ssh-debug.txt
tail -n 20 ssh-debug.txt

# Purpose: read server-side authentication events.
sudo journalctl -u ssh --since '10 minutes ago' | tail -n 20
sudo grep 'authlabuser' /var/log/auth.log | tail -n 10

# Purpose: inspect and reset failed attempt counts if configured.
sudo faillock --user authlabuser
sudo faillock --user authlabuser --reset

# Purpose: set the known lab password and retest.
sudo passwd authlabuser
```

Windows diagnostics:

```powershell
# Purpose: show account state and domain-wide lockout policy.
Get-LocalUser -Name AuthLabUser | Select-Object Name, Enabled, LockedOut
net user AuthLabUser
net accounts

# Purpose: read failed and successful logon events.
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddMinutes(-15)} -MaxEvents 3 |
    Select-Object TimeCreated, Id, Message | Format-List

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddMinutes(-15)} -MaxEvents 3 |
    Select-Object TimeCreated, Id, Message | Format-List

# Purpose: unlock the lab account and confirm the state.
net user AuthLabUser /active:yes
Get-LocalUser -Name AuthLabUser | Select-Object Name, Enabled, LockedOut
```

The `net user /active:yes` command is the documented way to re-enable a local account. The Computer Management console provides the same function through a graphical interface.

## Expected Output

Illustrative Linux status output:

```text
authlabuser P 11/25/2026 0 99999 7 -1
```

The `P` means a usable password is set. `L` would mean the account is locked and `NP` would mean no password.

Illustrative SSH client excerpt:

```text
debug1: Authentications that can continue: publickey,password
debug3: authmethod_is_enabled password
debug1: Next authentication method: password
Permission denied, please try again.
```

Illustrative server log line:

```text
Failed password for authlabuser from 127.0.0.1 port 54322 ssh2
```

Illustrative Windows 4625 field fragment:

```text
Failure Reason: %%2313
Status: 0xC000006D
Sub Status: 0xC000006A
```

A substatus of `0xC000006A` commonly means the password was incorrect. `0xC0000064` means the user name does not exist, and `0xC0000234` means the account is locked out. Confirm these values in Microsoft documentation for your build.

Illustrative account state after unlock:

```text
Name         Enabled LockedOut
----         ------- ---------
AuthLabUser True    False
```

## Technical Explanation

Authentication separates identification from proof. The account must exist and be usable. The supplied credential must match stored data. Policy may block the attempt after too many failures. The service that performs authentication must be running, and the client must offer an accepted method. A failure at any stage produces a similar user-facing message, which is why logs matter.

On Linux, PAM (Pluggable Authentication Modules) defines the check sequence. The `auth` stack verifies the credential, the `account` stack checks expiry and lockout, and the `password` stack handles changes. SSH adds its own negotiation before PAM is reached. `passwd -S` and `chage -l` reveal account-level state, while `faillock` reveals policy-driven lockouts.

On Windows, local authentication involves Winlogon, the Local Security Authority, and either the SAM database or domain services. Event ID 4625 records a failed logon with a status and substatus that identify the reason. Event ID 4624 records a success with a logon type that describes the session kind. Logon type 2 is interactive, type 3 is network, and type 10 is remote interactive.

```mermaid
flowchart TD
    A["Login attempt"] --> B{"Account exists and enabled?"}
    B -->|"no"| C["Account failure"]
    B -->|"yes"| D{"Credential correct?"}
    D -->|"no"| E["Credential failure"]
    D -->|"yes"| F{"Policy allows attempt?"}
    F -->|"no"| G["Lockout or restriction"]
    F -->|"yes"| H{"Service reachable?"}
    H -->|"no"| I["Service failure"]
    H -->|"yes"| J["Success"]
```

## Security Analysis

Authentication failures are both operational events and security signals. Repeated wrong passwords may indicate a forgotten credential, a misconfigured service, or a password-spraying attempt. The status and substatus fields separate these cases. Lockouts protect against guessing but can be used for denial of service if an attacker deliberately triggers them.

A disciplined method avoids harmful fixes. Resetting a password when the real cause is a locked account does not restore access and may create a new credential to manage. Disabling a lockout policy to restore access weakens security. The smallest correct fix is preferable: reset an expired password, unlock an account, restart a stopped service, or correct a client configuration.

Log retention matters. If the relevant events were never collected or were overwritten, the cause may be impossible to reconstruct. Central collection and time synchronisation make correlation reliable.

## Verification

- The Linux account status is recorded before and after the fix.
- SSH verbose output identifies the failing method.
- A matching server-side log line is found.
- The Linux account can authenticate after the correct fix.
- Windows 4625 records the reason for the failure.
- The Windows account unlocks and produces a 4624 event on success.
- No account remains locked or disabled at the end.
- The decision table maps each symptom to a cause.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ssh` reports `Connection refused` | SSH service not running | Start it inside the VM and retry |
| SSH accepts key but not password | Password authentication disabled in configuration | Confirm the server setting; use the documented lab method |
| `faillock` command not found | pam_faillock not configured or installed | Mark as not applicable and use account status instead |
| Windows 4625 status unclear | Field values differ by build | Record raw values and compare with Microsoft documentation |
| Unlock command not recognised | Wrong cmdlet name | Use `net user AuthLabUser /active:yes` as corrected above |
| Account locks immediately again | Background process retrying credentials | Identify the process inside the VM or restore the snapshot |

## Cleanup

1. Confirm both lab accounts are unlocked and enabled.
2. Remove the lab accounts and their home directories.
3. Delete the SSH debug and report files.
4. Shut down both VMs and restore the `authfix-clean` snapshots.

## Review Questions

1. Which PAM stack checks account expiry and lockout?
2. What does a substatus of `0xC000006A` usually mean on Windows?
3. What is the difference between logon type 2 and type 10?
4. Why can a lockout be both a protection and a risk?
5. Why is resetting a password not always the right fix?
6. Name one cause of failure that is not a credential problem.

## References

- [PAM — Linux man-pages](https://man7.org/linux/man-pages/man7/PAM.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [faillock(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ssh(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/ssh.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Event ID 4625 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) — Microsoft, current. Accessed 2026-11-25.
- [Event ID 4624 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017. Accessed 2026-11-25.
