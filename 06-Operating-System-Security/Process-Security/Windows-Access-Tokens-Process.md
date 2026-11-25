---
title: Windows Access Tokens in Processes
aliases:
  - Windows Access Tokens Process
  - Windows Process Tokens
tags:
  - operating-system-security
  - process-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Access Tokens in Processes

> [!info]+ Key idea
>
> A Windows access token is the kernel object that describes a process's identity and privileges. Every access check uses the token, so understanding tokens is essential for explaining privilege, impersonation, and User Account Control.

## Introduction

Windows does not attach user and group identifiers directly to a process in the same way Linux does. Instead it attaches an access token (a kernel object holding identity and privilege information). When a thread requests access to a file, registry key, or another process, the security reference monitor uses the thread's effective token to decide.

Tokens explain many Windows security behaviours. They explain why an administrator account can run a program with reduced privilege, why a service can impersonate a client briefly, and why a low-integrity process cannot write to a high-integrity object. They are also a common target in privilege escalation, because stealing a token can give an attacker another identity without cracking a password.

This note explains token structure, primary and impersonation tokens, integrity levels, privileges, token creation through logon and User Account Control, and how to inspect tokens. Linux credentials are covered in [[Process-Credentials-Process]].

## What a Token Contains

An access token holds several categories of information.

- User security identifier (SID). A globally unique value that names the user.
- Group SIDs. The groups the user belongs to, each with attributes that say whether the group is enabled, used for deny-only checks, or enabled by default.
- Privileges. Named rights such as `SeDebugPrivilege`, `SeLoadDriverPrivilege`, and `SeTakeOwnershipPrivilege`. Each privilege has a state of enabled or disabled.
- Integrity level. A mandatory label such as low, medium, high, or system. It is used by mandatory integrity control.
- Owner and primary group. Used when new objects are created.
- Default discretionary access control list. Applied to new objects when the creator does not specify one.
- Source and type. Whether the token is primary or impersonation, and where it came from.
- Session identifier and logon session. Used for auditing and isolation.
- Restricted SID list in restricted tokens. Adds extra checks that can only narrow access.

The token lives in kernel memory. User code refers to it through a handle (an indirect reference to a kernel object). The kernel validates the handle and the requested operation before using the token.

## Primary and Impersonation Tokens

A primary token represents the identity of a process. It is assigned when the process is created and normally stays for the process lifetime.

An impersonation token represents another identity temporarily. A server thread can impersonate a client so that access checks use the client's identity instead of the server's. This is how a file server enforces per-user permissions while running as one service process.

Impersonation levels control what the server may do with the client token:

- Anonymous. The client cannot be identified.
- Identify. The server can read the client identity but cannot use it for access checks.
- Impersonate. The server can perform access checks as the client on the local system.
- Delegate. The server can use the client identity on remote systems as well.

Delegation is powerful and must be granted explicitly in Active Directory. A server that holds a delegate-level token can act as the user across the network. Attackers who steal such tokens can move laterally.

> [!warning]+
>
> Never enable delegation broadly in a lab or production domain. Limit it to specific accounts and services, and monitor its use.

## Integrity Levels

Windows adds mandatory integrity control on top of discretionary access control. Every token has an integrity level, and every securable object has an integrity label. The default rule is simple: a subject may write to an object only if the subject's integrity level is equal to or higher than the object's level. Reading is generally allowed.

Common levels are:

| Level | Typical subject | Meaning |
|---|---|---|
| Low | Protected Internet Explorer mode, sandboxed renderers | Highly restricted |
| Medium | Standard user processes | Default for interactive users |
| High | Elevated administrator processes | Administrative operations |
| System | Services and kernel components | Highest integrity |

Integrity control explains why an elevated process is harder to attack from a standard process. Even when the user is an administrator, a medium-integrity process cannot send messages or write to objects labelled high integrity. This is a one-way barrier: a high-integrity process can interact downward, but not the reverse.

Internet Explorer and Edge use low-integrity renderers for web content. A compromise of the renderer cannot write to the user's documents because those objects are labelled medium. Modern browsers also use application containers and sandboxes, which add further restrictions.

## Privileges

Privileges are named rights that are not covered by ordinary file permissions. Examples include:

- `SeDebugPrivilege` allows opening other processes for debugging, which often leads to reading their memory.
- `SeLoadDriverPrivilege` allows loading and unloading device drivers.
- `SeTakeOwnershipPrivilege` allows taking ownership of objects.
- `SeBackupPrivilege` and `SeRestorePrivilege` allow reading and writing files regardless of their discretionary access control list, for backup operations.
- `SeShutdownPrivilege` allows shutting down the system.
- `SeImpersonatePrivilege` allows impersonation after authentication.

A privilege is meaningless unless it is enabled. Tokens contain privileges in a disabled state by default. A program must call `AdjustTokenPrivileges` to enable one. This design encourages programs to enable a privilege only for the moment they need it.

Attackers enumerate enabled privileges to decide what they can do. `SeImpersonatePrivilege` is especially dangerous in the hands of a compromised service, because certain token manipulation techniques can turn it into full system privilege. Defenders monitor for processes that enable privileges unexpectedly.

## User Account Control and Token Creation

When a user logs on, the Local Security Authority creates an access token. For a member of the Administrators group, User Account Control (abbreviated UAC) creates two tokens:

- A filtered token with administrator groups and privileges removed, used for most processes. This token has medium integrity.
- A full token with full administrator rights, used only after an elevation prompt. This token has high integrity.

When an application requests elevation, the consent or credential prompt appears on the secure desktop. If approved, the system creates a new process with the full token. That process is a separate process with a separate token; the original process keeps its filtered token. This is why an elevated window runs as a different process from the unelevated one.

UAC is not a security boundary in the strict sense, because there are documented ways for a medium-integrity process to trigger an elevation without user interaction in some configurations. It is best understood as a convenience boundary that reduces accidental exposure. True isolation comes from integrity levels, restricted tokens, and protected processes.

## The Token Flow Diagram

```mermaid
flowchart TD
    A["User logs on"] --> B["LSA creates logon session"]
    B --> C["Primary token created"]
    C --> D["UAC splits token for administrator"]
    D --> E["Filtered token medium integrity"]
    D --> F["Full token high integrity"]
    E --> G["Standard process"]
    F --> H["Elevated process"]
    G --> I["Access check at kernel"]
    H --> I
    I --> J["Allowed or denied"]
```

The diagram shows that a single logon can lead to two token variants. Both belong to the same user, but they grant different authority. This is why looking only at the user name in a process listing does not reveal its privilege.

## Practical Inspection

Inspect your own token with PowerShell:

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent() |
    Select-Object Name, User, AuthenticationType
```

`WindowsIdentity.GetCurrent` returns the identity of the current process. `Select-Object` keeps the name, security identifier, and authentication type. The expected output is a small table.

List groups in the token:

```powershell
([System.Security.Principal.WindowsIdentity]::GetCurrent()).Groups |
    ForEach-Object { $_.Value }
```

This reads the group security identifiers from the current token and prints their values. The expected output is a list of SID strings. Some entries are standard groups such as Everyone and Authenticated Users.

Check whether PowerShell is elevated:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
```

The expression wraps the current identity in a `WindowsPrincipal` and asks whether it is in the Administrator role. The expected output is `True` in an elevated session and `False` otherwise. Run this in a lab virtual machine.

List privileges with the Sysinternals tool `whoami`, which is part of Windows:

```cmd
whoami /priv
whoami /groups
```

`whoami /priv` prints privileges and their state. `whoami /groups` prints groups with type and attributes. The expected output is a table. Many privileges appear disabled, which is normal.

> [!note]+
>
> Command output varies by Windows version and account configuration. Treat the descriptions here as a guide to fields, not as a fixed expected text.

## Security Analysis

Token theft. If an attacker can read another process's memory or obtain a handle with the right access, they may extract or reuse its token. A token for a high-integrity process grants that authority. This is one reason `SeDebugPrivilege` is sensitive.

Impersonation abuse. A service that accepts client connections and impersonates without careful validation may allow an attacker to act with an unexpected identity. Servers should restrict impersonation levels and drop impersonation after the operation.

Token manipulation. Techniques exist to modify group membership in a token or to duplicate a token and attach it to a new process. These are documented in MITRE ATT&CK under access token manipulation. Detection focuses on process handle access, token-related system calls, and unusual parent-child relationships.

Integrity bypass attempts. A low-integrity process cannot write to a medium-integrity object directly. Attackers may try to find a medium-integrity process that will perform the write on their behalf. This is a reason to limit interprocess communication between integrity levels.

## Advanced Perspective

Windows stores tokens as kernel objects managed by the object manager. A token has a security descriptor that controls who may duplicate or query it. Duplicating a token requires `TOKEN_DUPLICATE` access; assigning it to a process requires `PROCESS_SET_INFORMATION` or `PROCESS_ASSIGN_SECURITY_INFORMATION` on the target. These access rights are part of [[Process-Permissions]].

Restricted tokens add a list of deny-only security identifiers. During an access check, the kernel evaluates both the normal token and the restricted list, and the object must satisfy both. AppContainers used by Windows Store apps and sandboxed browsers rely on this mechanism. A restricted token can never grant more access than its parent token.

Service hardening uses per-service SIDs and restricted token settings. A service can be configured with a token that contains only its own SID and a small set of groups. Even if the service is compromised, it cannot access resources belonging to other services or the user.

> [!important]+
>
> A token is a set of authority, not a password. Possessing one can be as powerful as knowing credentials, so protect process handles and memory accordingly.

## Historical Background

Windows NT introduced access tokens when it was designed in the late 1980s and early 1990s. The designers wanted a general access-control model that could support local resources, network resources, and impersonation. The result was a token object separate from the process, which allowed a server thread to adopt a client identity temporarily. This was more flexible than the Unix model, where identity is attached directly to the process.

Integrity levels were added in Windows Vista as part of User Account Control. The goal was to protect elevated processes from unelevated ones even when both belonged to the same user. Mandatory integrity control added a one-way check that discretionary permissions could not override.

Later versions added restricted tokens for sandboxed applications and per-service identifiers for service hardening. Protected processes raised the bar further. Each addition addressed a specific weakness observed in real attacks: malware running as the same user as its victim, services with excessive rights, and browsers handling hostile content.

## Common Mistakes and Misconceptions

One mistake is assuming that an administrator account always runs with full privilege. With User Account Control, most processes use a filtered token. Only an explicitly elevated process uses the full token. Checking the integrity level or the elevated state is more informative than checking group membership.

A second mistake is thinking that a disabled privilege is gone. It remains in the token and can be enabled by the process. A compromised process can enable its own privileges. Defenders should monitor privilege enablement rather than only token contents.

A third mistake is treating impersonation as harmless. A server that impersonates a client and then performs actions on the local system is effectively running with that client's authority. If the client is malicious and impersonation is allowed, this can become a privilege escalation path.

A fourth mistake is confusing the logon session with the process. Several processes may share a logon session and token. Terminating one process does not end the session or invalidate the token.

> [!important]+
>
> A token is authority in object form. Protect the process that holds it, because code execution in that process inherits the token.

## Troubleshooting Token Issues

When a program cannot access a resource, check the token identity first, then group membership, then privilege state, then integrity level. A common surprise is that a group is present but marked deny-only, so it cannot grant access. Another is that a privilege exists in the token but is disabled.

When a low-integrity process cannot write to a file, inspect the file's mandatory label. Tools such as Process Explorer and `icacls` can show labels. Do not change labels on production systems without testing; use a lab virtual machine.

## Token Review Checklist

Use this list when assessing a Windows process.

- Identify whether the process uses a filtered or full token.
- Record the integrity level and compare it with the objects it writes.
- List privileges and note which are enabled rather than merely present.
- Check for impersonation and note its level.
- Look for restricted security identifiers that narrow access.
- Confirm that service processes use per-service identities.
- Monitor token duplication and assignment events in endpoint telemetry.

Each check reveals a different dimension of authority. Two processes with the same user name can have very different effective power, so the user name alone is never enough.

## Summary

A Windows access token is a kernel object that defines a process's user, groups, privileges, integrity level, and default security settings. Primary tokens represent processes; impersonation tokens represent clients temporarily. User Account Control splits an administrator's token into filtered and full versions. Integrity levels create a one-way barrier between trust levels. Inspect tokens with `WindowsIdentity`, `whoami /priv`, and `whoami /groups`. Token theft and impersonation abuse are serious threats, defended by handle permissions, restricted tokens, and service hardening.

## References

- [Access tokens (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-25.
- [Windows Access Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-25.
- [Mandatory Integrity Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [User Account Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-25.
- [AdjustTokenPrivileges function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-adjusttokenprivileges) — Microsoft. Accessed 2026-11-25.
- [whoami — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1134 Access Token Manipulation](https://attack.mitre.org/techniques/T1134/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1068 Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/) — MITRE. Accessed 2026-11-25.
