---
title: Windows Access Tokens
aliases:
  - Windows Security Tokens
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Access Tokens

> [!info]+ Key idea
> A Windows access token is the kernel object that describes a process or thread identity, group membership, privileges and integrity level, and it is the subject side of every access check.

## 1. Fundamentals

An access token is a data structure that LSASS creates after successful authentication. It describes who the user is and what the user may do. Every process has a primary token. Every thread may carry an impersonation token while serving a client.

The token is attached to the process object by the Process Manager. When a thread opens a file or registry key, the Security Reference Monitor uses the token as the subject. It does not query the account database each time. That design is fast, but it means changes to group membership do not appear in existing tokens until the user logs on again or the token is explicitly replaced.

Tokens contain several categories of information. The user security identifier identifies the account. Group security identifiers list every group the user belongs to, including well-known groups. Privileges are system-wide capabilities such as SeDebugPrivilege. The default owner and default discretionary access control list decide ownership of new objects. The integrity level security identifier places the subject in the mandatory integrity hierarchy.

> [!note]+ Token versus password
> A token is not a password and cannot be used to authenticate remotely by itself. It is a local authorization structure. Stolen tokens can still be reused locally through impersonation, which is why they are valuable to attackers.

## 2. Technical Internals

Windows distinguishes several token types. A primary token is attached to a process. An impersonation token is attached to a thread and temporarily overrides the process token. Impersonation levels control what the server may do with the client identity: anonymous, identification, impersonation or delegation. Delegation is the strongest because it lets the server present the client identity to a remote service.

A filtered token is produced by User Account Control. It contains the same user identifier as the full token, but the Administrators group is marked as deny-only and most privileges are removed or disabled. This is the token used by the standard user session. See [[UAC-Windows]].

A restricted token contains two lists of security identifiers. During an access check, access is granted only when both the normal identifiers and the restricted identifiers allow it. Sandboxed applications such as browsers use restricted tokens to limit what child processes can touch. AppContainer tokens add capabilities and a package-specific security identifier for store applications.

Tokens hold privileges in an array. Each privilege has a name and a state: enabled, disabled or removed by default. A disabled privilege does not take part in access checks until a process enables it with AdjustTokenPrivileges. Several privileges are assigned to administrators by default, including SeTakeOwnershipPrivilege and SeLoadDriverPrivilege. User rights assignment policy controls which accounts receive them.

The integrity level is stored as a group in the token with a special attribute. The Security Reference Monitor reads it during the mandatory integrity stage of the access check. A low integrity process cannot write to a medium integrity object, even when the discretionary list would allow it. See [[Windows-Integrity-Levels-Sec]].

```mermaid
flowchart TD
    A["LSASS authenticates user"] --> B["Token created"]
    B --> C["User SID and group SIDs inserted"]
    C --> D["Privileges assigned from policy"]
    D --> E["Integrity SID attached"]
    E --> F{"Administrator account"}
    F --> G["Full token retained"]
    F --> H["Filtered token created for session"]
    H --> I["Processes start with filtered token"]
    G --> J["Elevation may replace token"]
    I --> K["Security Reference Monitor uses token"]
    J --> K
```

The diagram shows that a single authentication can produce two tokens. This is the foundation of User Account Control.

## 3. Security Analysis

Tokens are the primary identity object in Windows access control. If an attacker can obtain a token with stronger groups or privileges, the reference monitor will treat them as legitimate. Token theft therefore outperforms many exploits.

Common techniques include duplicating a token from a privileged process and using it to start a new process. This requires PROCESS_QUERY_INFORMATION and PROCESS_DUP_HANDLE rights on the source. Defences include protecting high-value processes with stricter security descriptors and Protected Process Light, and restricting who holds debug privileges.

A second risk is token impersonation in services. A service that accepts untrusted clients and impersonates them may accidentally perform privileged actions with the client token, or fail to revert and keep a low privilege context. Developers must call RevertToSelf after impersonation.

A third risk is stale membership. Because tokens are snapshots, removing a user from a group does not take effect until the token is refreshed. Incident responders should terminate sessions rather than rely only on directory changes.

> [!warning]+ Tokens are snapshots
> Group membership and privileges are captured at token creation. A directory change does not alter an existing token. Logoff and logon again, or replace the token, to apply changes.

## 4. Practical Implementation

These commands inspect tokens. Reading your own token is safe.

```powershell
whoami /user
```

The whoami utility prints the user security identifier from the current token. The user parameter limits output. This is the identity the reference monitor matches against object entries.

```powershell
whoami /groups
```

The groups parameter prints all group security identifiers and the integrity level. Look for well-known groups such as Everyone, Users and Administrators, and for the Mandatory Label entry.

```powershell
whoami /priv
```

The priv parameter prints privileges and their state. Disabled privileges appear but do not affect access checks until enabled. This output helps explain why some operations fail despite administrator membership.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().AuthenticationType
```

This static .NET call returns the authentication type of the current identity, such as Kerberos or NTLM. It takes no parameters and is read-only.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().Groups | Select-Object -First 10 Value
```

The Groups property returns the group security identifiers in the current token. Select-Object limits output to ten and prints the string values. This is a managed view of the same data that whoami shows.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName, StartTime
```

Get-Process selects the current process. Select-Object prints basic metadata. A long-lived process may hold an old token, which explains stale group membership.

```powershell
Get-Command whoami -Syntax
```

Get-Command prints syntax for whoami. Confirm available parameters on your Windows version before scripting.

> [!important]+ No modification
> Do not enable privileges or replace tokens in this exercise. AdjustTokenPrivileges is a privileged operation and belongs in an authorized lab.

## 5. Advanced Topics

Token manipulation is a major research area. Tools can add a security identifier to a token through undocumented routines, but modern Windows validates identifier lists more strictly. Most attackers instead steal a complete token from another process because that requires only documented handle operations.

Access tokens also matter for service hardening. A service running as LocalSystem holds powerful privileges. Configuring it to run as a managed service account with fewer rights reduces the impact of a compromise. Windows restricts which privileges a service can request and supports a restricted service SID that lets administrators grant access to only that service.

Restricted tokens and AppContainers implement sandboxing. A browser renderer may run with a token that denies access to the user's documents and to most of the file system. A compromise of the renderer then has limited impact. This is an example of defence in depth built on the same token mechanism.

For detection, monitor token-related events. Event 4672 records a special logon in which privileged privileges were assigned. Event 4703 records a token adjustment. Sysmon process access events can reveal a process opening another with the rights needed for token theft. [[Windows-Security-Auditing]] and [[Sysmon-OS]] cover collection.

## 6. Token Worked Example

Consider a user who belongs to Users, Remote Desktop Users and a custom group called Finance. At logon LSASS queries the account database and builds a token. The token contains the user security identifier, four group identifiers including the well-known Everyone and Authenticated Users identifiers, a set of privileges assigned through policy, a default owner, a default discretionary access control list and a medium integrity level identifier.

A process started by this user receives a copy of the token. When the process opens a file, the reference monitor scans the file descriptor and matches against every identifier in the token. A deny entry for Everyone affects this user just as much as a deny entry for the user identifier, because Everyone is present in the token. This is why a broad deny entry can have unexpected consequences.

If the user is a member of the local Administrators group, LSASS also creates a filtered token. The user identifier is unchanged. The Administrators identifier is still present but marked deny-only, so it can be used to deny access but not to grant it. Privileges such as SeLoadDriverPrivilege are removed. The integrity level is medium rather than high. A process using this token can read a high-integrity object in many cases but cannot write to it.

When the user approves an elevation, the Application Information service starts a new process with the full token. That token has the Administrators group enabled, the privileges restored and a high integrity level. The same user identity now passes access checks that previously failed. Nothing about the account changed; only the token attached to the process changed.

Impersonation adds another variant. A service running as LocalSystem accepts a request from a client and impersonates the client for the duration of the request. During impersonation the thread uses the client token, so file access is checked against the client's identifiers. If the service forgets to revert, later work continues under the client identity and may fail in confusing ways. Developers must call RevertToSelf in a finally block or equivalent cleanup path.

Restricted tokens are used by sandboxed applications. A browser may create a renderer with a token that contains the normal user identifiers plus a restricted identifier set. The reference monitor evaluates object descriptors twice and grants only when both pass. The renderer can read many user files but cannot write to sensitive locations. A compromise of the renderer is therefore contained.

## 7. Token Lifecycle and Troubleshooting

Tokens are created at logon, inherited at process creation and live until the last handle to them is closed. They are not updated when group membership changes in the directory. An administrator who removes a user from a privileged group will not see the change in that user's already running processes. Terminating the user's sessions and logging on again is the reliable fix.

When diagnosing an unexpected access result, read the token from the affected process rather than from your own shell. whoami shows the current process token, which may differ from the service or application being investigated. Sysmon process creation events include the user and integrity level of the new process, which helps compare the two.

> [!warning]+ Token theft bypasses authentication
> An attacker who duplicates a privileged token does not need the account password. Protect high-value processes with strict descriptors and limit debug privileges.

## Summary

An access token is the subject of a Windows access check. It holds user and group identifiers, privileges, default object settings and an integrity level. Primary and impersonation tokens serve processes and threads. Filtered and restricted tokens reduce privilege. Token theft and stale membership are the main security issues.

## Cross-Links

- [[Windows-SIDs-Sec]] explains the identifiers inside tokens.
- [[Security-Reference-Monitor]] uses the token in its algorithm.
- [[UAC-Windows]] produces filtered tokens.
- [[Windows-Access-Check-Flow]] joins token and descriptor.

## References

- [Access tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. 2026. Accessed 2026-11-25.
- [Impersonation levels](https://learn.microsoft.com/en-us/windows/win32/secauthz/impersonation-levels) — Microsoft. 2026. Accessed 2026-11-25.
- [Restricted tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens) — Microsoft. 2026. Accessed 2026-11-25.
- [Privileges](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
