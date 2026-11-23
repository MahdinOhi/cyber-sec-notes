---
title: Principle of Least Privilege
aliases:
  - Least Privilege
  - PoLP
tags:
  - system-security
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Principle of Least Privilege

> [!info]+ Key idea
>
> Every user, process, and service should have only the rights it needs to do its job, nothing more, and only for as long as it needs them. When a compromise happens, least privilege decides whether it stays small or becomes total.

## Definition and origin

The principle of least privilege states that a principal — a user, process, or service — should be able to access only the information and resources necessary for its legitimate purpose. The policy is associated with Saltzer and Schroeder's 1975 paper, which listed it as one of eight design principles, though the underlying idea appears in earlier work on protection systems.

The key words are "only" and "necessary." Least privilege is not the same as denying everything; it is granting precisely enough. It also has a temporal dimension: privileges should be held for the shortest practical time. A user who needs administrative rights for one task should obtain them for that task and lose them afterwards, rather than carrying them all day.

The motivation is damage limitation. Software contains bugs, and people make mistakes. If a service with a remote vulnerability runs as root, the bug becomes full machine control. If it runs as an unprivileged account with access to one directory, the same bug becomes a contained incident.

> [!note]+ Privilege is broader than "admin"
>
> Reading a specific file, binding to a privileged port, loading a kernel module, and restart a service are all privileges. Least privilege applies to each one, not just to the top-level administrator account.

## Levels of privilege on a host

Modern operating systems provide several mechanisms that help implement least privilege.

- User and group IDs: the kernel checks every filesystem access against a process's effective user and group IDs (Linux) or security identifier and token (Windows).
- Privilege separation within a service: many daemons start as root to bind a low-numbered port, then drop privileges and continue as a dedicated account. SSH and web servers commonly do this.
- Role-based access control and groups: rights are attached to roles or groups rather than individuals, making review easier.
- Just-in-time elevation: tools such as sudo (Linux) or User Account Control (Windows) grant elevated rights for a specific command or action, with an audit record.
- Capabilities: Linux can grant a narrow slice of root power, such as binding to port 80, without granting full root. This is more precise than an all-or-nothing switch.
- Mandatory access control: systems such as SELinux and AppArmor add a second layer of policy that can restrict even root-level processes; see [[Security-Controls]].
- Containers and sandboxes: isolation mechanisms restrict what a process can see and do, though container escape remains possible when configuration is weak.

## Implementing least privilege

A workable process looks like this.

1. Inventory the accounts and services on the host. You cannot restrict what you have not found.
2. Determine the minimum rights each needs: files to read and write, ports to bind, commands to run, and network destinations to reach.
3. Create dedicated accounts for services rather than reusing a human account or a shared one.
4. Remove unnecessary group memberships, especially administrative ones.
5. Replace direct administrator use with delegated, audited elevation.
6. Reduce set-user-ID (SUID) and set-group-ID programs to the minimum, because they grant elevated rights when executed by ordinary users.
7. Apply filesystem permissions so that write access is granted only where required.
8. Verify and review regularly, because privileges accumulate over time.

Step 8 is the one most often skipped. Privileges are usually added in response to a problem and rarely removed when the problem disappears.

## Real examples

### An over-privileged web service

A web application runs as `root` because a developer found that its log directory was not writable otherwise. An attacker finds a file-upload flaw and writes a script into the web root; because the process is root, the script can read `/etc/shadow` and install a persistent service. The correct fix is a dedicated `webapp` account, ownership of just the log and upload directories, and a port above 1024 or a narrowly granted capability for port 80.

### Admin by default

Every member of the IT team logs in with a domain administrator account for daily work. Opening a malicious attachment gives the attacker that same administrator token, with access to every host. The fix is a standard user account for daily work plus a separate privileged account used only through a controlled elevation path, with multi-factor authentication.

### A backup agent with too much power

The backup agent runs with full administrative rights so it can read every file. Its network interface is exposed, and it has a weak password. An attacker compromises the agent and reads everything, then deletes backups. Least privilege here means a dedicated backup account that can read only approved paths and write only to the backup destination, with deletion rights held by a different role — a [[Separation-of-Duties]] control.

### Excessive sudo rules

A sudoers entry reads `labuser ALL=(ALL) NOPASSWD: ALL`. One compromised session grants unrestricted root without a password prompt or reliable attribution. A narrower entry names a single command:

```text
# /etc/sudoers.d/lab-delegation — lab example
# Allow restart of one service only; sudo logs every use.
labuser ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

The wildcard `ALL` is the danger sign. Always edit sudoers with `visudo`, which checks syntax before saving; a broken sudoers file can lock you out of administrative access.

## Auditing privileges on Linux

The following commands are read-only and safe. Assume Ubuntu 24.04; illustrative output is labelled.

```bash
# Example output (illustrative)
id labuser
# uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),27(sudo)

getent group sudo
# sudo:x:27:labuser
```

`id` shows effective identity and group membership; `getent group sudo` lists members of the sudo group. Membership is effectively administrative power on most Ubuntu installations. Compare the list against the authorised admin roster.

```bash
sudo -l
# Example output on Ubuntu 24.04 (illustrative)
# User labuser may run the following commands on lab-host:
#     (root) NOPASSWD: /usr/bin/systemctl restart nginx
```

`sudo -l` shows what the current user may run through sudo. It requires the user's password by default. Review this output for `ALL` entries and for commands that can be abused — for example, permitting an editor as root is effectively permitting a shell, because most editors can spawn one.

```bash
# List SUID/SGID executables on one filesystem (read-only lab audit)
find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -ls 2>/dev/null | head -n 15
# Example output (illustrative, abbreviated)
#   12345   88 -rwsr-xr-x 1 root root 52640 Jan 10  2025 /usr/bin/passwd
#   12346   44 -rwsr-xr-x 1 root root 32128 Jan 10  2025 /usr/bin/su
```

`-perm -4000` matches the set-user-ID bit, `-perm -2000` the set-group-ID bit, and `-ls` prints details. SUID programs run with the file owner's privileges, so an unexpected SUID binary is a serious finding. Compare results against a known-good baseline; some, like `passwd` and `su`, are legitimate.

To see which account a service runs as:

```bash
systemctl cat nginx.service | grep -E 'User=|Group='
# Example output (illustrative)
# User=www-data
# Group=www-data
```

`systemctl cat` prints the unit definition; the `User=` and `Group=` directives reveal the privilege context. If neither appears, the service usually runs as root — a prompt for investigation.

On Windows:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-LocalGroupMember -Group "Administrators" | Select-Object Name, PrincipalSource
# Name                  PrincipalSource
# ----                  ---------------
# LABHOST\Administrator Local
# LABHOST\labadmin      Local

sc.exe qc sshd | Select-String "SERVICE_START_NAME"
# SERVICE_START_NAME : LocalSystem
```

`Get-LocalGroupMember` lists members of the local Administrators group; `sc.exe qc` shows a service's configuration, including the account it runs under. `LocalSystem` is a highly privileged account — acceptable only where the service genuinely needs it.

> [!warning]+ Change control
>
> Removing group membership or changing a service account can break software or lock you out. In a lab, take a snapshot first, keep a second administrative session open, and verify with a read command after each change.

## Violations and how they happen

- Convenience during installation: "run as admin so it works" becomes permanent.
- Default configurations: some products still ship with overly broad defaults.
- Credential reuse: the same password for a service and an administrator account merges two privilege domains.
- Privilege creep: users move teams and keep old group memberships.
- Broad delegation: wildcard sudo rules or "everyone is a local admin" policies.
- Shared accounts: a generic `svc` account used across many systems accumulates rights everywhere.
- Nested groups: membership is several levels deep, so the effective privilege is not obvious from a single list.

Defences include periodic access reviews, automated alerts on administrative group changes, baselines of expected service accounts, and a rule that every privilege grant has an owner and an expiry.

## Detection and advanced considerations

Monitor for new administrative accounts, changes to sudoers, new SUID binaries, services changed to run as a higher-privileged account, and privileged commands executed by unexpected users. [[Accountability]] supplies the logging foundations; Module 6 covers detection in more depth.

Just-in-time privilege and privileged access workstations are enterprise patterns built on the same idea: expose administrative rights only where and when needed, and from a hardened endpoint. Cloud environments add another dimension, where an over-scoped identity role can expose an entire account; the same principle applies with different syntax.

Least privilege interacts with usability, one of the classic principles in [[Security-Principles]]. If the legitimate path to elevated rights is too slow, people create shortcuts. Design the controlled path to be convenient enough that it is actually used.

## Summary

Least privilege limits the damage of bugs, mistakes, and stolen credentials by granting only the necessary rights, to the right principal, for the shortest time. It applies to users, services, files, ports, and every other capability. Implementation requires inventory, dedicated accounts, careful delegation, and regular review; commands such as `id`, `sudo -l`, `getent group`, `find -perm`, and `sc qc` let you verify the result.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [sudoers manual page](https://www.sudo.ws/docs/man/sudoers.man/) — sudo Project, current. Accessed 2026-11-23.
- [Microsoft Learn: User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
