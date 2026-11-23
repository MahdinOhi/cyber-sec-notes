---
title: Registry Security
aliases:
  - Windows Registry Security
  - Registry ACLs and Auditing
tags:
  - system-security
  - secure-configuration
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Registry Security

> [!info]+ Key idea
>
> The Windows registry is the central store for operating system and application settings, including many security controls. Securing it means controlling who can read or write sensitive keys, auditing changes to those keys, and treating registry edits as controlled changes rather than quick fixes.

## Version assumptions

Assume Windows Server 2022 or Windows 11 23H2 with PowerShell 7.4. Registry paths and value names are fairly stable, but some settings are edition-specific or added in later builds. Confirm with `Get-ComputerInfo` and check Microsoft Learn for the exact value on your build.

> [!warning]+ Options differ by version
>
> Editing the wrong registry view is a common error on 64-bit systems: 32-bit applications may read `Wow6432Node`, while 64-bit processes read the main path. Confirm which view a setting uses before changing it, and export the key before editing.

## Registry structure

The registry is a hierarchical database. Its root sections, called hives, include:

- HKLM (HKEY_LOCAL_MACHINE): machine-wide settings.
- HKCU (HKEY_CURRENT_USER): settings for the current user.
- HKCR (HKEY_CLASSES_ROOT): file associations and COM registrations.
- HKU (HKEY_USERS): loaded user profiles.
- HKCC (HKEY_CURRENT_CONFIG): current hardware profile.

Each hive contains keys, which can hold subkeys and values. A value has a name, a type such as `DWord`, `String`, or `MultiString`, and data.

The diagram shows the hierarchical relationship and the flow from a policy tool to a registry value to a consuming service.

```mermaid
flowchart TD
    G["GPO or Local Security Policy"] --> H["Writes to registry values"]
    E["Administrator edits registry directly"] --> H
    H --> K["HKLM or HKCU key with values"]
    K --> ACL["ACL on the key controls who can read or write"]
    ACL --> S["Service reads value at startup or refresh"]
    S --> P["Effective behaviour"]
    A["Audit policy records access to the key"] --> L["Security event log"]
```

The important point is that the registry is a mechanism, not a policy by itself. Whoever can write the value controls the behavior, so the ACL on the key matters as much as the value.

## Sensitive keys

Several areas deserve particular protection.

| Registry area | Controls | Why sensitive |
|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` | Authentication, LAN Manager level, LSA protection | Weak values downgrade authentication |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` | UAC and related policy | Disabling UAC removes a key boundary |
| `HKLM\SYSTEM\CurrentControlSet\Services` | Service configuration and image paths | Can be used for persistence |
| `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon` | Logon behavior and shell | Can be abused to run attacker code at logon |
| `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager` | Boot and session settings | Affects kernel and driver behavior |

## Before and after: sensitive value change

INSECURE example, disabling LSA protection and allowing weak authentication:

```text
HKLM\SYSTEM\CurrentControlSet\Control\Lsa
    RunAsPPL = 0
    LmCompatibilityLevel = 1
```

SECURE replacement:

```text
HKLM\SYSTEM\CurrentControlSet\Control\Lsa
    RunAsPPL = 1
    LmCompatibilityLevel = 5
```

What changed and why:

- `RunAsPPL = 1` enables LSA protection (Protected Process Light), making it much harder for malware to read credentials from the LSASS process memory.
- `LmCompatibilityLevel = 5` requires NTLMv2 and refuses LM and NTLM. [[Authentication-Configuration]] explains the protocols.

Apply with PowerShell:

```powershell
$lsa = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
Set-ItemProperty -Path $lsa -Name RunAsPPL -Value 1 -Type DWord
Set-ItemProperty -Path $lsa -Name LmCompatibilityLevel -Value 5 -Type DWord
Get-ItemProperty -Path $lsa | Select-Object RunAsPPL, LmCompatibilityLevel
```

Required privileges: administrator, and a reboot is required for `RunAsPPL`. Expected result: values read back as 1 and 5. Common error: enabling `RunAsPPL` with an unsigned third-party authentication filter driver installed, which can prevent boot; check compatibility first.

> [!warning]+ Export before editing
>
> Use `reg export "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" C:\lab\lsa-backup.reg` before changing values, and record how to restore. A bad registry edit can prevent the system from booting.

## Registry ACLs with PowerShell

Registry keys have ACLs just like files. The .NET registry provider exposes them through `Get-Acl` and `Set-Acl`.

INSECURE example, a key writable by all users:

```text
HKLM\SOFTWARE\LabApp\Settings
    ACL includes Users with FullControl
```

SECURE replacement:

```powershell
# Create or inspect a lab key and tighten its ACL
$path = 'HKLM:\SOFTWARE\LabApp\Settings'
New-Item -Path $path -Force | Out-Null
$acl = Get-Acl $path
# Remove broad access and grant read only to Users, full control to Administrators
$acl.Access | Where-Object { $_.IdentityReference -like '*Users*' } | ForEach-Object { $acl.RemoveAccessRule($_) | Out-Null }
$read = New-Object System.Security.AccessControl.RegistryAccessRule(
  'BUILTIN\Users',
  [System.Security.AccessControl.RegistryRights]::ReadPermissions -bor [System.Security.AccessControl.RegistryRights]::QueryValues,
  [System.Security.AccessControl.AccessControlType]::Allow)
$acl.AddAccessRule($read)
Set-Acl -Path $path -AclObject $acl
(Get-Acl $path).Access | Format-Table IdentityReference, RegistryRights, AccessControlType
```

What changed and why:

- Removing the broad `Users` full-control entry stops ordinary users from changing application settings that may affect security.
- Adding a read-only rule preserves legitimate visibility while preventing modification.
- `Set-Acl` writes the new security descriptor, and the final command lists the resulting ACEs for verification.

Required privileges: administrator for HKLM keys. Expected result: `Users` appears with read rights only and `Administrators` retains full control. Common error: removing all access and locking out the application; always retain a needed principal.

## Auditing registry access

Detecting attempts to tamper with sensitive keys requires auditing. The command-line tool `auditpol` enables subcategories such as "Registry" under "Object Access".

```powershell
# Enable success and failure auditing for registry access
auditpol /set /subcategory:"Registry" /success:enable /failure:enable
auditpol /get /subcategory:"Registry"
```

Auditing a specific key requires a system access control entry (SACL). In PowerShell this is done with `Set-Acl` on the key's `Audit` rules, or more commonly through the Registry Editor advanced security settings. When enabled, access to the key generates event IDs such as 4656 (handle requested) and 4663 (attempt to access an object) in the Security log.

INSECURE example, no registry auditing configured:

```text
Audit: Registry subcategory = No auditing
```

SECURE replacement:

```text
Audit: Registry subcategory = Success and Failure
SACL on HKLM\SOFTWARE\LabApp\Settings logs write attempts by all users
```

What changed and why: without auditing, a registry change leaves no dedicated security event; with it, tampering generates evidence that can be correlated with process creation events. [[Configuration-Auditing]] covers evidence collection in more depth.

> [!note+] Audit volume
>
> Enabling registry auditing broadly produces large log volumes. Target sensitive keys with SACLs and monitor only what you can review. Configure log size and retention so events are not overwritten quickly.

## Common mistakes

- Editing a value without checking whether a GPO rewrites it at the next refresh.
- Assuming a value is effective without rebooting or refreshing policy.
- Ignoring the 32-bit versus 64-bit registry view.
- Removing inherited permissions without understanding which system principals need access.
- Treating registry hardening as a substitute for patching or application control.

## Verification checklist

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' | Select-Object RunAsPPL, LmCompatibilityLevel
(Get-Acl 'HKLM:\SOFTWARE\LabApp\Settings').Access | Format-Table IdentityReference, RegistryRights, AccessControlType
auditpol /get /subcategory:"Registry"
gpresult /r
```

## Summary

The registry is the central configuration store for Windows and a high-value target because writing a value changes system behavior. Sensitive areas include LSA, UAC, services, Winlogon, and the session manager. Secure practice sets values such as `RunAsPPL=1` and `LmCompatibilityLevel=5`, restricts key ACLs with `Get-Acl` and `Set-Acl`, audits access with `auditpol` and SACLs, and exports keys before editing. Always verify effective values and check for GPO overrides.

## References

- [Microsoft Learn — Registry (Windows)](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Set-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-acl) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — auditpol](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Registry security and ACLs](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-security-and-access-rights) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — reg export](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-export) — Microsoft, current. Accessed 2026-11-23.
