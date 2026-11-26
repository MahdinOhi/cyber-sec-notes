---
title: User and Group Enumeration for Privilege Escalation
aliases:
  - User and Group Enumeration PE
  - Identity Enumeration for Privilege Escalation
tags:
  - penetration-testing
  - privilege-escalation
  - enumeration
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: beginner
created: 2026-11-26
updated: 2026-11-26
---

# User and Group Enumeration for Privilege Escalation

> [!info]+ Key idea
>
> Identity enumeration answers who exists, who the current process is, and which groups grant power. Group membership often matters more than the account name, because privileges attach to groups and tokens.

> [!warning]+ Authorization boundary
>
> Enumerate identities only inside an authorized lab or an engagement with written scope. Do not collect real personal data, do not copy account stores, and do not use discovered identities against systems outside the scope.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, paths, and output shapes are illustrative and were not executed on a live host.

Identity enumeration is the first local step in every privilege analysis. It is read-only and safe when scoped. The tester records the current identity, all accounts, all groups, and the memberships that stand out. On Linux the sources are `/etc/passwd`, `/etc/group`, `/etc/shadow` metadata, and commands such as `id` and `groups`. On Windows the sources are local account cmdlets, the Security Identifier (SID) model, and domain directory queries in authorized labs. This note explains each source and how to interpret it. [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]] explain how identity becomes authority.

## 1. Fundamentals

### What identity enumeration produces

A complete identity picture has four parts:

1. The current process identity, including effective and real identifiers.
2. The list of local accounts and whether they are active.
3. The list of groups and their members.
4. The mapping from groups to rights on files, services, and directory objects.

The fourth part is where enumeration becomes analysis. A group name alone means little. A group that owns a service binary or appears in a sudo rule is significant.

### Linux identity sources

Linux stores account data in plain-text files. `/etc/passwd` lists users with a name, numeric identifier, primary group identifier, home directory, and login shell. `/etc/group` lists groups, group identifiers, and member names. `/etc/shadow` stores password hashes and aging data and is normally readable only by root. A tester must never copy a real shadow file. In a lab, recording that access is denied is the correct result for a standard user.

Commands provide a friendlier view. `whoami` prints the effective user name. `id` prints real and effective user and group identifiers plus supplementary groups. `groups` prints group names. `getent passwd` and `getent group` consult the system naming service, which may include directory sources.

### Windows identity sources

Windows identifies accounts by SID rather than by name. A SID is a unique value that remains stable when an account is renamed. Built-in groups have well-known SIDs. Local accounts are stored in the Security Accounts Manager database; domain accounts live in Active Directory. Commands expose these as readable names and SIDs. `whoami /user`, `whoami /groups`, `Get-LocalUser`, and `Get-LocalGroupMember` are the common native tools. In a domain lab, directory queries require authorization and appropriate rights.

### Why group membership dominates

Permissions and privileges are usually assigned to groups. A user account may look harmless while its memberships grant access to backup folders, remote management groups, or delegated directory rights. On Linux, supplementary groups often control access to devices such as the Docker socket. On Windows, membership in a group such as Administrators or Backup Operators changes the token at next logon. Always compare current token groups with configured group memberships; a difference may indicate a stale token.

## 2. Core theory

### Real and effective identifiers on Linux

A Linux process has a real user identifier and an effective user identifier. The real identifier identifies who started the process. The effective identifier is used for most permission checks. A set-user-ID program changes the effective identifier to the file owner. The saved set-user identifier allows a privileged program to switch between the two. Supplementary groups are attached to the process and are part of every access check.

Understanding this distinction prevents a classic mistake. A process may show a real user of `student` and an effective user of `root`. Reporting the real user only would hide the actual authority. The command `id` prints both forms when they differ, and `/proc/self/status` shows them as separate fields.

### SIDs, group SIDs, and token composition on Windows

A Windows access token holds a user SID and a list of group SIDs. Some group SIDs are enabled, and some are deny-only. A deny-only SID is used only to deny access. Token privileges are separate from SIDs. Integrity level is a separate label. When the tester reads `whoami /groups`, all three appear in one view. That is why the command is more useful than a simple user name query.

### Group scope and nesting in domains

In an authorized Active Directory lab, groups can be nested. A user belongs to group A, which belongs to group B, which is granted a right. Token group membership may not show the full nested expansion until logon. Directory tools can compute effective membership. [[Active-Directory-Privilege-Escalation-Concepts]] covers the enterprise case. Do not assume that a single group query is complete.

### Naming services and caches

Linux may use the Name Service Switch to resolve users from files, LDAP, or other sources. Windows caches logon credentials and group membership locally. A lab test may show a group that no longer exists in the directory, or may omit a newly added group. Record the logon time and note that a fresh session may be needed before applying changes.

### Account state matters

A disabled account cannot log on normally, but its SID may still appear in access control lists. A locked account may be unlocked by policy. A service account may have no interactive logon right but still be used by a service. Record state as well as name. On Windows, `Get-LocalUser` shows enabled status and last logon. On Linux, the shell field in `/etc/passwd` and the password field in `/etc/shadow` indicate account properties; a standard user can read the former but usually not the latter.

## 3. Technical internals

### Linux account file formats

An illustrative line from `/etc/passwd` has colon-separated fields: user name, password marker, user identifier, primary group identifier, comment, home directory, and shell. The identifier zero belongs to root. System accounts usually have identifiers below a configured threshold and a non-interactive shell. A user identifier that is duplicate or unexpectedly zero is a serious finding in a lab.

An illustrative `/etc/group` line has group name, password marker, group identifier, and a comma-separated member list. A user's primary group does not appear in the member list of that group, which often confuses students. `id` shows the primary group through its `gid` field anyway.

```bash
# Illustrative commands. NOT_TESTED on a live host.
whoami
id
groups
getent passwd
getent group
getent group sudo
```

Purpose and flags: `getent` queries the naming service and prints matching entries. `getent group sudo` prints the membership of the sudo group on Debian-family systems; the group may be named `wheel` on RHEL-family systems. Expected output is one or more colon-separated lines. Interpretation focuses on unexpected members and on identifiers of zero. Common errors include a missing `getent` on minimal images, in which case `cat /etc/passwd` works for local files only. Limitations include directory-backed entries that may be slow or unavailable.

### Windows local account and group queries

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /user
whoami /groups
Get-LocalUser | Select-Object Name,Enabled,LastLogon
Get-LocalGroupMember -Group "Administrators"
Get-LocalGroupMember -Group "Users"
```

`whoami /user` prints the current SID. `whoami /groups` prints SIDs and integrity. `Get-LocalUser` lists accounts with state. `Get-LocalGroupMember` lists members of a named group. Expected output is a table of names and SIDs. Interpretation asks whether any standard lab account is in an administrative or operational group. Localized Windows builds use different group names, so use the SID where a name is uncertain. Common errors include access denied without elevation and an empty result when a group has no explicit members beyond its default primary members.

### Mapping identity to rights

Enumeration is incomplete until identity is connected to rights. On Linux the connection is file ownership, group ownership, mode bits, access control lists, sudo rules, and capabilities. On Windows it is access control lists on securable objects and privileges in the token. A practical method is to pick the groups returned by `id` or `whoami /groups` and search for objects whose owner or access control entry references them. That search is the subject of [[Permission-Misconfigurations]] and the native command notes.

### Special identities

- Linux root. UID 0 with full discretionary authority.
- Windows LocalSystem. A built-in account used by services with extensive local rights.
- Windows Administrators. A built-in group whose members hold elevated tokens after confirmation.
- Service accounts. Identities used by services rather than people. Often hold narrow rights, but sometimes are over-privileged.
- Container root. UID 0 inside a namespace, which may not equal host root.

Each special identity changes how a finding is interpreted. A service account in a privileged group may make a separate escalation path unnecessary.

## 4. Practical implementation

### Lab setup

Create a Linux virtual machine with two standard accounts and a lab group that owns a writable directory. Create a Windows virtual machine with two standard accounts, one of which is in a lab-only operational group. Isolate both machines and snapshot them. Use fictional names. Do not connect to a real directory.

### Linux procedure

1. Capture the current identity.
   ```bash
   whoami
   id
   groups
   ```
2. List accounts and groups.
   ```bash
   getent passwd
   getent group
   ```
3. Identify privileged groups by name and identifier.
   ```bash
   getent group sudo
   getent group wheel
   ```
4. Inspect the credential view of the process.
   ```bash
   grep -E '^(Uid|Gid|Groups):' /proc/self/status
   ```
5. Record any account with identifier zero, any unexpected group member, and any account with an interactive shell that should not have one.
6. Save output with timestamps in the lab evidence folder.

### Windows procedure

1. Capture current token facts with `whoami /user`, `whoami /groups`, and `whoami /priv`.
2. List local users and groups with PowerShell.
3. Inspect membership of privileged groups.
4. Compare configured membership with token membership.
5. Review service accounts from `Get-CimInstance Win32_Service`.
6. Save output with timestamps.

### Interpretation worksheet

| Identity source | Finding | Why it matters | Follow-up note |
|---|---|---|---|
| `id` shows supplementary group `docker` | Group grants socket access | May control container runtime | [[Container-Privilege-Boundaries]] |
| `whoami /groups` shows high integrity | Elevated token already present | Session is above medium | [[Windows-Token-Privileges]] |
| `getent group sudo` lists lab user | Delegated command rights | Candidate for delegated abuse | [[Sudo-Misconfigurations]] |
| `Get-LocalGroupMember` shows standard user in Administrators | Excessive membership | Full elevation available | [[Mitigation-and-Hardening-PE]] |

### Common errors and limitations

- A group name differs between distributions or Windows languages. Prefer numeric identifiers or SIDs.
- A nested domain group does not appear fully in a local token query. Record the limitation.
- Access to `/etc/shadow` is denied for a standard user. That is expected and should not be reported as a flaw.
- Output can be long. Use filters but record the filter so the evidence is reproducible.
- Local account data may be cached. A new logon can change observed membership.

## 5. Advanced practice

### Correlating identity with file access

Once groups are known, search for objects they own or can write. On Linux, `find / -xdev -group <group>` and `getfacl` show the relationship. On Windows, `icacls` and `Get-Acl` show access control entries naming the group. This correlation turns a list of names into a path. Do it in the lab only.

### Identity in privileged processes

List the owners of running processes and services. A process owned by a group member may be influenced by that member. A service configured to run as a domain account requires checking that account's rights in the authorized directory. Record both the configured account and the actual process owner.

### Automation and its limits

Enumeration scripts such as LinPEAS, WinPEAS, Linux Smart Enumeration, and Seatbelt collect identity facts automatically. [[LinPEAS-and-Linux-Smart-Enumeration]] and [[WinPEAS-and-Seatbelt]] explain their checks. The scripts can miss nested groups and can produce stale results if a logon occurs during collection. Native commands remain the verification method.

### Reporting identity findings

A finding about excessive group membership needs a clear root cause, the exact group, how membership was observed, and the rights it grants. Do not report a user name without context. Do not include real personal data. Use lab accounts and fictional identifiers in examples.

## Detection

Identity enumeration from a legitimate user is not suspicious by itself. Detection focuses on unusual breadth or context. Signals include a single account running many identity queries in a short period, a process enumerating local groups after an unusual parent process, and a standard account querying privileged group membership repeatedly. On Windows, event logs record some account management and group membership queries. On Linux, audit rules can watch reads of account files. Centralize logs and correlate with process lineage. A tester running `whoami` once is normal. A script that enumerates every account and group on a host after a web service spawns a shell is notable. [[Privilege-Escalation-Detection]] develops this reasoning.

## Hardening

Minimize account count and group membership. Remove users from administrative groups unless they need those rights. Give service accounts only the rights required for their function; prefer managed service accounts on Windows. Review local groups on a schedule and remove stale members. On Linux, audit `/etc/passwd` for unexpected UID 0 accounts and restrict access to account files. On Windows, review membership of Administrators, Backup Operators, and other powerful groups. Protect account databases with strong permissions. Apply the same review to directory delegation in authorized domains. [[Mitigation-and-Hardening-PE]] collects the controls.

## Cleanup

If the lab exercise created accounts or group memberships, remove them and verify removal. Restore snapshots. Delete saved command output after the report is written, keeping only approved evidence. Confirm no lab account was added to a privileged group on any other system. Record any unreverted change.

## Summary

Identity enumeration establishes who exists and what groups grant. On Linux use `whoami`, `id`, `groups`, `getent`, and `/proc/self/status`. On Windows use `whoami /user`, `whoami /groups`, `Get-LocalUser`, and `Get-LocalGroupMember`. Always connect identity to rights, and keep the work inside an authorized lab.

## Account store details and edge cases

Linux account files contain more nuance than a first reading suggests. The second field of `/etc/passwd` is a password marker, not a password hash on modern systems. A value of `x` means the hash lives in `/etc/shadow`. An asterisk or an exclamation mark usually means the account cannot be logged into with a password. A blank field is unusual and deserves investigation in the lab. The numeric identifier matters more than the name: two entries with identifier zero are both root-equivalent, and a duplicate identifier creates ambiguity in ownership checks. The home directory and shell fields indicate whether an account is intended for interactive use. A system account with an interactive shell may be intentional for a service, but it should be documented.

Windows account state has similar subtleties. A disabled account still has a SID and may appear in access control lists. A built-in account can be renamed, which is why SID-based analysis is more reliable than name-based analysis. Local groups can contain domain groups in a domain-joined lab, so a local group query may not show the full set of principals who can exercise the group's rights. Token group membership is computed at logon. After changing group membership in the lab, a new logon is normally required before the token reflects the change. Recording the logon time in the evidence note makes this clear.

## Practice questions for the lab

1. Run `id`, `whoami`, and `groups` in the lab. Explain which fields would change if a set-user-ID program were executed.
2. Find an account with identifier zero in `/etc/passwd` and explain why the name is less important than the identifier.
3. In the Windows lab, compare a user's group list before and after a group change and a new logon. Explain the difference.
4. Explain why a disabled account can still matter in an access control list.
5. Use `getent` to query a group and explain how the result can differ from reading `/etc/group` directly.
6. Write one sentence that connects a group membership to a concrete object right in the lab.

## Mapping enumeration results to later notes

The value of identity enumeration is the follow-up it enables. Use the following map when writing the analysis worksheet.

| Enumeration result | Question to ask | Follow-up |
|---|---|---|
| User in a delegated command policy | Which commands and arguments are allowed | [[Sudo-Misconfigurations]] |
| Group owns a writable directory | Which privileged process reads it | [[Permission-Misconfigurations]] |
| Service account with powerful rights | Which token privileges are enabled | [[Windows-Token-Privileges]] |
| Account in a privileged domain group | Which directory objects are delegated | [[Active-Directory-Privilege-Escalation-Concepts]] |
| UID 0 account inside a container | How is it mapped on the host | [[Container-Privilege-Boundaries]] |

Each row turns a fact into a testable hypothesis. A hypothesis that cannot be tested in the lab is recorded as unresolved rather than reported as confirmed.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [getent(1) — Linux manual page](https://man7.org/linux/man-pages/man1/getent.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Security identifiers — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-identifiers) — Microsoft. Accessed 2026-11-26.
- [Get-LocalUser — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft. Accessed 2026-11-26.
- [Get-LocalGroupMember — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember) — Microsoft. Accessed 2026-11-26.
- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
