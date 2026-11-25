---
title: Windows Security Identifiers
aliases:
  - Windows SIDs
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Identifiers

> [!info]+ Key idea
> A security identifier, shortened to SID, is the immutable numeric label Windows uses for users, groups, computers and integrity levels, and it is the value actually compared during access checks.

## 1. Fundamentals

Windows does not use account names for access control. It uses security identifiers. A SID is a variable-length binary value printed in a standard string form such as S-1-5-21-3623811015-3361044348-30300820-1013. The string begins with an revision number, an identifier authority, a set of subauthorities and a relative identifier.

The machine SID is shared by local accounts on a computer. The relative identifier, shortened to RID, distinguishes individual accounts. The built-in Administrator account normally has RID 500, and the Guest account has RID 501. Domain accounts use the domain SID plus a RID.

Well-known SIDs are fixed values that exist on every Windows system. Examples include Everyone, Users, Administrators, System, Local Service and Network Service. Because they are constant, an administrator can build policy that refers to them across machines. An attacker also knows them, which is why SID filtering matters.

Service SIDs were added to allow policies to target a specific service rather than an account. A service SID is derived from the service name and can be added to a file's access list. This is safer than granting rights to LocalSystem because it limits the grant to one service.

Integrity level SIDs are also well-known values. They express levels such as low, medium, high and system. The Security Reference Monitor compares them during the mandatory integrity stage of an access check. See [[Windows-Integrity-Levels-Sec]].

> [!note]+ Names are labels
> Renaming a built-in account does not change its SID. Policy that refers to the SID continues to apply. This is both useful for stability and important for auditing.

## 2. Technical Internals

The SID string format follows a fixed structure. The first field is the revision, currently 1. The second field is the identifier authority, commonly 5 for the NT authority. The remaining fields are subauthorities. The last subauthority is usually the relative identifier.

A local account SID combines the machine SID with the account RID. A domain account SID combines the domain SID with the account RID. A SID history attribute can contain previous SIDs from a migrated domain. During an access check, the Security Reference Monitor considers both the current SID and entries in the SID history. This supports migration but creates a risk: if an attacker can inject a privileged SID into SID history, the token gains that privilege without the account actually being a member.

SID filtering between domains blocks the acceptance of SID history entries that do not belong to trusted domains. Administrators should enable SID filtering on trust relationships unless migration requires otherwise.

Well-known SIDs are defined in Microsoft documentation and appear in many security descriptors. The Everyone SID includes all users regardless of authentication in older configurations, which is why broad Everyone grants are dangerous. Modern Windows excludes anonymous users from Everyone by default, but the group still includes every authenticated user and Guest.

```mermaid
flowchart TD
    A["Account name supplied at logon"] --> B["LSASS resolves name to SID"]
    B --> C["SID placed in access token"]
    C --> D["Object security descriptor lists SIDs"]
    D --> E["Security Reference Monitor compares values"]
    E --> F{"Match found"}
    F --> G["Access denied"]
    F --> H["Check group and privilege stages"]
    H --> I["Final decision"]
```

The diagram shows that names are only an input convenience. The comparison that decides access uses numeric SIDs.

## 3. Security Analysis

SIDs are stable and predictable, which helps administrators but also helps attackers. Well-known SIDs such as the domain Administrators group are common targets in access lists. An attacker who can edit a security descriptor can add a SID they control.

SID history abuse is a classic domain attack. If an attacker compromises a domain controller and adds a privileged SID to a user's SID history, that user appears to hold privileges in trusting domains. Defences include SID filtering, disabling SID history where migration is complete, and monitoring changes to account attributes.

Machine SID reuse was once a concern when cloned machines shared the same local account SIDs. Modern Windows handles this through Sysprep during deployment. Administrators should still verify that cloned lab machines have unique machine identities.

Another consideration is service SID grants. Granting rights to a service SID is safer than granting rights to a broad group, but it requires that the service runs under the expected identity. A misconfigured service that runs as a different account will not match the SID and will fail.

> [!warning]+ SID filtering matters
> A trust that accepts arbitrary SID history can turn a low-privilege account into a privileged one across domains. Review trust configuration in multi-domain environments.

## 4. Practical Implementation

These commands display SIDs safely.

```powershell
whoami /user
```

The whoami utility prints the current user SID. The user parameter limits output. This is the value compared against object security descriptors.

```powershell
whoami /groups
```

The groups parameter prints every group SID in the current token. Review this list when diagnosing why an access check succeeded or failed.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
```

This static .NET call returns the current user identity. The User property is a SecurityIdentifier object and Value prints its string form. It is read-only.

```powershell
$sid = [System.Security.Principal.SecurityIdentifier]::new('S-1-5-32-544')
$sid.Translate([System.Security.Principal.NTAccount]).Value
```

The first line creates a SecurityIdentifier object from the string for the built-in Administrators group. The Translate method converts it to an NT account name. This demonstrates that names and SIDs are two views of the same identity. No system state changes.

```powershell
Get-LocalUser | Select-Object Name, Sid, Enabled
```

Get-LocalUser lists local accounts. Select-Object prints name, SID and enabled state. The Sid property shows the machine SID plus the account RID. This is a safe inventory step.

```powershell
Get-Command Get-LocalUser -Syntax
```

Get-Command prints syntax for Get-LocalUser to confirm parameter names before scripting.

> [!note]+ Built-in RIDs
> RID 500 is the built-in Administrator and RID 501 is Guest. These values are fixed by convention. Verify them in your environment rather than assuming a renamed account is absent.

## 5. Advanced Topics

SID history is stored in an attribute of user and group objects in Active Directory. During token creation LSASS adds those SIDs to the token. The reference monitor then matches them like normal group SIDs. Migration tools populate the attribute so that users keep access during a domain move. Attackers abuse the same mechanism.

Domain SIDs can be discovered from event logs and from token information. A forensic analyst uses them to attribute actions to an account even after the account is renamed or deleted. SIDs survive renames, which makes them more reliable than names in reports.

Service SIDs use a deterministic format based on the service name. Group Policy can add them to restricted groups and file permissions. This is a practical hardening step for services that need access to a folder, because it avoids granting rights to an entire account.

Researchers study SID filtering and trust relationships. A one-way trust with SID filtering enabled blocks SID history attacks from the trusted domain. Without it, a compromised trusted domain can forge SIDs belonging to the trusting domain. This is a high-impact configuration error in complex enterprises.

## 6. SID Worked Example

A local account named LabUser has a security identifier built from the machine SID plus relative identifier 1001. The machine SID is generated during installation and is stored in the local Security Accounts Manager database. Renaming LabUser to LabAdmin does not change the identifier. Any security descriptor that names the old identifier continues to grant access to the renamed account. This is why renaming the built-in Administrator account does not remove its privileges.

A domain account named Alice has an identifier built from the domain SID plus a relative identifier. The domain SID is the same on every domain controller, so the identifier is stable across the domain. When Alice logs on to a workstation, LSASS queries a domain controller for her group membership and places her user identifier and group identifiers in the token. The reference monitor uses those values regardless of the display name.

Well-known identifiers are constant across all Windows installations. The Administrators group identifier ends in 544, Users ends in 545, System is S-1-5-18, Local Service is S-1-5-19 and Network Service is S-1-5-20. The Everyone identifier is S-1-1-0. Because these values never change, a descriptor can grant access to a group without knowing which accounts belong to it. Group membership is resolved at logon and placed in the token.

Service identifiers are derived from service names. A policy can grant a folder right to a specific service identifier rather than to LocalSystem. This narrows the grant to one service. If the service is misconfigured and runs under a different account, the identifier will not match and access will fail, which is a useful failure mode because it is safe.

Integrity identifiers use the S-1-16 prefix. Medium integrity is 8192 and high integrity is 12288 in decimal. These identifiers appear in tokens and object labels. The reference monitor compares them during the mandatory policy stage. A low integrity process that tries to write to a medium integrity file is denied even when the user identifier matches an allow entry.

SID history supports domain migration. When an account moves from one domain to another, the old identifier can be stored in the SID history attribute so that resources in the old domain remain accessible. During token creation LSASS adds those identifiers to the token. The reference monitor treats them like normal group identifiers. This is useful during migration and dangerous afterward, because an attacker who can edit the attribute may add a privileged identifier.

SID filtering on trust relationships blocks this abuse. A trusting domain configured with SID filtering rejects identifiers that do not belong to the trusted domain. Migration plans often require temporarily relaxing the filter, then restoring it when the move is complete. An administrator should record when the filter was changed and when it was restored.

## 7. Troubleshooting Identifier Problems

When access fails after an account rename or migration, compare identifiers rather than names. Use whoami /user and Get-LocalUser to see the current values. If a resource was granted to an old identifier, the account may still have access through SID history even though the name looks different.

When a service cannot read a protected resource, check which identifier the service actually runs under. Get-CimInstance Win32_Service reports the service account name. Compare that with the service identifier in the descriptor. A mismatch is a common configuration error.

> [!note]+ Reporting advice
> In incident reports, record security identifiers rather than account names. Names can be renamed or deleted, while identifiers remain stable evidence of who acted.

## Summary

Security identifiers are the numeric identities Windows compares during access checks. They include user, group, machine, service and integrity level values. SIDs survive renames and appear in tokens and security descriptors. SID history supports migration but can be abused across trusts.

## Cross-Links

- [[Windows-Access-Tokens-Sec]] holds SIDs in the subject.
- [[Windows-Security-Descriptors]] holds SIDs in the object.
- [[Windows-Integrity-Levels-Sec]] uses special SIDs for mandatory levels.
- Domain identity governance: `11-Identity-and-Access-Management/`.

## References

- [Security identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers) — Microsoft. 2026. Accessed 2026-11-25.
- [Well-known SIDs](https://learn.microsoft.com/en-us/windows/win32/secauthn/well-known-sids) — Microsoft. 2026. Accessed 2026-11-25.
- [SID history](https://learn.microsoft.com/en-us/windows/win32/adschema/a-sidhistory) — Microsoft. 2026. Accessed 2026-11-25.
- [Service SIDs](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-identifiers) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
