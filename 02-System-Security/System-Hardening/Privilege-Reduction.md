---
title: Privilege Reduction
aliases:
  - Least Privilege in Practice
  - sudo and UAC
  - Administrative Privilege Control
tags:
  - system-security
  - hardening
  - privilege
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Privilege Reduction

> [!info]+ Key idea
>
> Privilege reduction means that administrative power is granted narrowly, for a specific task, for a limited time, and with a record of who used it. On Linux this is mostly the job of sudo and Polkit; on Windows it is User Account Control, Local Security Policy, and Group Policy. The goal is that no account or process is permanently more powerful than its job requires.

## From principle to practice

[[Principle-of-Least-Privilege]] states that a subject should have only the permissions it needs. Applying it to an interactive administrator raises a practical problem: people sometimes need to install software, restart services, or edit system files. The answer is not to make everyone root all the time, but to separate the normal identity from the administrative one and to cross the boundary deliberately.

Two models are common:

- On Linux, a user logs in as an ordinary account and uses `sudo` to run selected commands as root, authenticating with their own password and leaving an audit record.
- On Windows, a user logs in with a standard user token and User Account Control (UAC) prompts for consent or credentials when an operation needs elevation.

Both models share the same ideas: friction at the boundary, accountability through the individual account, and a record of elevated actions. This note explains the mechanics and hardening decisions. The exact content of configuration files such as `/etc/sudoers` is handled in Module 3's [[User-and-Group-Configuration]] and [[Authentication-Configuration]].

> [!warning]+ Privilege changes are a common lockout cause
>
> Editing sudoers or UAC policy incorrectly can remove every administrative path. Always edit sudoers with `visudo`, keep a root session open until the new rule is tested, and test in a lab VM first. Write the rollback command before making the change.

## Linux: why root avoidance matters

The root account has UID 0 and bypasses nearly all permission checks. If a user stays logged in as root, every mistake and every malicious payload they run inherits that power. Logging in as root also destroys accountability when several people share the credential.

The standard approach is:

- Log in as a named user account.
- Grant that account limited sudo rights.
- Keep root locked to password login where practical, using sudo to obtain a root shell when genuinely needed.
- Record every sudo invocation.

Check the current situation:

```bash
# Who am I and what can I do?
id
sudo -l

# Which accounts have UID 0?
awk -F: '$3 == 0 { print $1 }' /etc/passwd

# Which groups can use sudo?
getent group sudo
getent group wheel
```

`sudo -l` lists the commands the current user is allowed to run and is the single most useful verification command after a sudoers change.

## `sudo`: purpose, syntax, and behaviour

`sudo` (originally "substitute user do") runs a command as another user, by default root. It reads rules from `/etc/sudoers` and files in `/etc/sudoers.d/`.

```bash
# Syntax: sudo [-u USER] [options] COMMAND
# Privileges: the invoking user needs a matching sudoers rule; root needs none.

sudo systemctl restart ssh.service          # run one command as root
sudo -u labsvc /usr/local/bin/lab-daemon    # run as a different user
sudo -i                                      # start an interactive root shell
sudo -l                                      # list your privileges
sudo -v                                      # refresh the cached credential timestamp
sudo -k                                      # invalidate the cached timestamp
```

Important behaviours:

- By default sudo asks for the invoking user's password, not root's. This preserves accountability.
- A successful authentication is cached for a short period (15 minutes by default on many systems), so subsequent sudo commands may not prompt. `sudo -k` clears it, which is useful before leaving a desk.
- `sudo -i` gives a login shell with root's environment; `sudo -s` gives a shell without a full login. Both are broader than running a single command, so prefer explicit commands where possible.
- Every invocation is logged, normally through syslog or journald, which links into [[Logging-and-Auditing]].

Possible errors: `USER is not in the sudoers file. This incident will be reported.` means no matching rule; `sudo: a terminal is required to read the password` occurs in scripts, so use a tightly scoped NOPASSWD rule only where necessary and understand the risk. Verification: `sudo -l` after a change shows effective rights.

Security implication: granting `ALL` to a user is equivalent to giving them root. Even without `ALL`, many commands can be abused: an editor, a package manager, or a command that accepts a path argument may allow escaping to a shell. Module 5's [[Vulnerability-Validation]] discusses this class of privilege escalation.

## `visudo`: safe sudoers editing

Never edit `/etc/sudoers` with a normal editor. `visudo` locks the file, checks syntax before saving, and refuses to install a broken configuration that would lock out all sudo users.

```bash
# Purpose: edit the sudoers policy with syntax validation.
# Syntax: sudo visudo [-f FILE]
# Privileges: root or sudo.
sudo visudo

# Validate a file without editing it:
sudo visudo -c

# Validate an included file explicitly:
sudo visudo -c -f /etc/sudoers.d/lab-admins
```

Illustrative rule (conceptual, placed in a file under `/etc/sudoers.d/`):

```text
# Example rule for a lab; adjust groups to your environment.
# %labadmins ALL=(root) /usr/bin/systemctl restart ssh.service, /usr/bin/apt update
Cmnd_Alias SERVICE_CTL = /usr/bin/systemctl restart ssh.service
%labadmins ALL=(root) SERVICE_CTL
```

Reading the rule: `%labadmins` is a group, `ALL` after it means all hosts, `(root)` means it may run as root, and the command list restricts what may be run. `Cmnd_Alias` groups commands for readability.

Expected output from a successful check:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo visudo -c
/etc/sudoers: parsed OK
/etc/sudoers.d/lab-admins: parsed OK
```

Possible errors: `>>> /etc/sudoers: syntax error near line 42 <<<` means visudo found a mistake and will not save; choose the option to re-edit. A rule that lists a command path that does not exist will parse but not match. Verification: `sudo -l -U labuser` shows another user's effective rules when run as root.

> [!important]+ Rollback for a sudoers change
>
> Keep an existing root shell open, or know the console recovery procedure. If a change breaks sudo, restore the previous file from backup (`sudo cp /etc/sudoers.bak /etc/sudoers` from the root shell), then run `visudo -c` again. Never close the only administrative session before a new rule has been tested.

## Polkit: fine-grained privilege for desktop and system services

Polkit is a Linux framework that lets unprivileged processes ask privileged services to perform actions on their behalf. It is often seen in desktop environments: mounting a USB drive, changing network settings, or restarting a system can be authorised without giving the user full root access.

Concepts:

- An action is a named operation defined by a service, such as `org.freedesktop.systemd1.manage-units`.
- A subject is the process requesting the action, including its user and session.
- Rules in `/etc/polkit-1/rules.d/` and `/usr/share/polkit-1/actions/` decide whether the subject is allowed, rejected, or must authenticate.

Inspect and test:

```bash
# List Polkit actions and check whether a user is authorised.
pkaction | head -20
pkcheck --action-id org.freedesktop.systemd1.manage-units --process $$ -u
```

`-u` allows an unprivileged query. Illustrative output might be `yes`, `no`, or `auth_admin`, meaning administrative authentication is required. Policy authoring is a configuration task covered in Module 3's [[Linux-Security-Configuration]]; the hardening decision here is to prefer Polkit actions over broad sudo rules where a suitable action exists.

## Windows: User Account Control

UAC is a security mechanism that makes applications and users run with a standard user token by default, even when the account is an administrator. When an operation needs elevation, Windows asks for consent (if the user is an administrator) or for administrator credentials (if the user is standard).

This matters because malware launched by an administrator user does not automatically get full privilege; it runs with the filtered token and must trigger a prompt. It also creates a visible boundary that can alert the user to suspicious behaviour.

Configure UAC through Local Security Policy (`secpol.msc`) under Security Options, or through Group Policy at Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options. Relevant settings include:

- User Account Control: Run all administrators in Admin Approval Mode.
- User Account Control: Behavior of the elevation prompt for administrators.
- User Account Control: Detect application installations and prompt for elevation.
- User Account Control: Only elevate executables that are signed and validated, a stricter option that can break legitimate software.

Inspect the current state with PowerShell:

```powershell
# Purpose: read UAC-related registry values.
# Privileges: none to read; administrator to change.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
EnableLUA                  : 1
ConsentPromptBehaviorAdmin : 5
PromptOnSecureDesktop      : 1
```

`EnableLUA = 1` means UAC is enabled. Setting it to 0 disables UAC, which is a serious weakening and requires a reboot; it should never be done on a hardened host. `PromptOnSecureDesktop` keeps the prompt on a dimmed secure desktop, protecting it from spoofing.

Possible errors: changes may not take effect until reboot or `gpupdate /force`. Verification: re-read the registry values and run `gpresult /r` to see which policy is winning. Group Policy is introduced in [[Secure-System-Baselines]].

Avoid running as the built-in Administrator account: it has UAC disabled by default in some configurations and is a well-known target. Use a named administrative account with UAC enabled, or a standard user plus elevation.

## Windows: limiting administrative privilege further

Beyond UAC, privilege reduction on Windows includes:

- Keeping users out of the local Administrators group unless their role requires it.
- Reviewing group membership with `Get-LocalGroupMember -Group 'Administrators'` and removing unnecessary accounts with `Remove-LocalGroupMember`.
- Using Local Security Policy to grant only needed user rights, such as "Adjust memory quotas for a process" or "Load and unload device drivers," both of which are powerful and should rarely be delegated.
- Using Group Policy Restricted Groups to control membership centrally.
- Preferring a dedicated, low-privilege service account for each service, as described in [[Process-and-Daemon-Security]].
- Applying Windows Defender Application Control to limit which binaries can run, so even an elevated user cannot execute arbitrary code. WDAC is introduced in [[Introduction-to-System-Hardening]] and covered in Module 6.

Illustrative removal of an unnecessary administrator:

```powershell
# WARNING: confirm another administrative account works before removing membership.
Remove-LocalGroupMember -Group 'Administrators' -Member 'LAB-VM01\labuser'
Get-LocalGroupMember -Group 'Administrators'
```

## Attack, defence, and trade-offs

Attackers want privilege because it unlocks credential theft, disabling of security tools, and persistence. Common techniques include exploiting a vulnerable service running as SYSTEM, abusing an over-broad sudo rule, bypassing UAC, and finding a second UID 0 account. Hardening answers with minimal service privilege, tightly scoped sudo rules, UAC, and continuous monitoring of privilege use.

The costs are real. A standard user cannot install software without help, which increases support load. UAC prompts can be clicked through by an inattentive user, so they are a boundary rather than a guarantee. Frequent sudo prompts can push administrators toward `sudo -i` and broad shells, defeating the purpose. The balance is achieved by writing precise rules that cover legitimate work, using named accounts, and logging everything.

> [!tip]+ Prefer command-scoped sudo over broad shells
>
> A rule allowing exactly `systemctl restart` for one service is far safer than `ALL`. Where a tool has many dangerous options, restrict the argument list or use a wrapper script with fixed arguments. Keep the wrapper script owned by root and not writable by the users who may call it.

## Advanced considerations

Modern Linux systems add further layers: sudo can require multi-factor authentication through PAM, Polkit rules can be written to require admin authentication for specific actions, and mandatory access control can restrict what root itself may do. On Windows, Credential Guard and LSA Protection reduce the chance that an elevated foothold turns into domain-wide compromise. These are advanced enterprise topics that build on the basics here and are expanded in Module 6.

Monitoring is the final piece. Alert on sudo use outside maintenance windows, on new members of privileged groups, and on UAC prompts from unexpected processes. The log sources are described in [[Logging-and-Auditing]].

## Summary

Privilege reduction keeps administrative power separate from everyday identity. Use sudo with `visudo`-validated, command-scoped rules and Polkit where it fits; on Windows keep UAC enabled, avoid the built-in Administrator, and control privileged group membership with Local Security Policy or Group Policy. Test every change with `sudo -l`, `visudo -c`, or registry and group queries, and keep a root session or break-glass account open until verification succeeds.

## References

- [sudoers(5) manual page](https://www.sudo.ws/docs/man/sudoers.man/) — Todd C. Miller / sudo project, current. Accessed 2026-11-23.
- [visudo(8) manual page](https://www.sudo.ws/docs/man/visudo.man/) — Todd C. Miller / sudo project, current. Accessed 2026-11-23.
- [polkit(8) manual page](https://www.freedesktop.org/software/systemd/man/latest/polkit.html) — freedesktop.org, current. Accessed 2026-11-23.
- [User Account Control settings and configuration](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration) — Microsoft Learn, current. Accessed 2026-11-23.
- [Local Security Policy (Windows Server documentation)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/local-security-policy) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
