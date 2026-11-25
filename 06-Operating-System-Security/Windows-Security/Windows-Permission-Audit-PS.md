---
title: Windows Permission Audit with PowerShell
aliases:
  - PowerShell Permission Audit
tags:
  - operating-system-security
  - windows-security
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Permission Audit with PowerShell

> [!info]+ Key idea
> A PowerShell permission audit reads security descriptors from files, folders and registry keys, converts them into readable rows and flags broad or inherited entries for review.

## 1. Fundamentals

A permission audit answers who can access important objects. On Windows that means reading security descriptors and interpreting their entries. PowerShell provides Get-Acl for this purpose.

The audit should be read-only. It collects owner, group, access entries, inheritance flags and audit entries. It does not change permissions. This makes it safe to run on production systems with appropriate read rights.

The output is most useful when it is structured. Instead of printing raw descriptors, a script converts each access control entry into a row with object path, trustee, rights, type and inheritance state. Analysts can sort and filter those rows.

Broad entries are the main focus. Full control granted to Users, Everyone or Authenticated Users on a sensitive path is a common misconfiguration. Inherited deny entries also deserve review.

> [!note]+ Effective access
> A single entry does not tell the whole story. Group membership and inheritance affect the result. A script that lists entries is a starting point, not a final verdict.

## 2. Technical Internals

Get-Acl returns a descriptor object. Its Owner and Group properties are security identifiers. Its Access property is a collection of access control entries. Each entry has IdentityReference, FileSystemRights or RegistryRights, AccessControlType and IsInherited.

The Sddl property returns a compact string. SDDL is useful for comparison and documentation because it is stable across languages. An analyst can save the original SDDL before any change and restore it later.

The Audit property returns system audit entries. Viewing them may require SeSecurityPrivilege. A permission audit should include both DACL and SACL where the machine policy allows.

Some objects restrict descriptor reading. A script must handle access denied errors without stopping. Use ErrorAction with SilentlyContinue and report which objects could not be read.

Registry keys use a different provider path. Get-Acl accepts registry provider paths such as HKLM:\SOFTWARE\Example. The rights type is RegistryRights rather than FileSystemRights, but the approach is the same.

```mermaid
flowchart TD
    A["Define target paths"] --> B["Get-Acl reads descriptors"]
    B --> C["Handle read errors safely"]
    C --> D["Expand access entries into rows"]
    D --> E["Flag broad trustees"]
    E --> F["Flag inherited deny entries"]
    F --> G["Export structured report"]
```

The diagram shows the simple pipeline. Every step is read-only and tolerant of errors.

## 3. Security Analysis

The main value of a permission audit is finding over-permissioned objects. Common examples include a service binary writable by standard users, a startup folder writable by Everyone, and a registry run key writable by a broad group.

The main risk is false positives. Many Windows directories intentionally grant broad read access. The audit should focus on write and full-control rights on sensitive paths rather than every entry.

A second risk is incomplete coverage. A script that checks only the top-level folder may miss a protected child with weaker permissions. Enumerate recursively when the directory is small enough, and accept the extra runtime.

A third risk is that listing entries does not compute effective access. A user may be denied by a group entry even when a direct allow exists. Use an effective access tool when a precise answer is required.

> [!warning+] Never fix by broad denial
> Adding a broad deny entry can break applications and lock out administrators. Investigate and apply a narrow, documented change instead.

## 4. Practical Implementation

The following script is read-only. It audits a small set of paths and flags broad write rights.

```powershell
$targets = @(
    'C:\Windows\System32\drivers\etc\hosts',
    'C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup'
)
```

The array holds two sensitive paths. Add or remove paths for your environment. This line only stores strings in memory.

```powershell
$rows = foreach ($target in $targets) {
    $acl = Get-Acl -Path $target -ErrorAction SilentlyContinue
    if (-not $acl) { continue }
    foreach ($entry in $acl.Access) {
        [pscustomobject]@{
            Path       = $target
            Owner      = $acl.Owner
            Trustee    = $entry.IdentityReference.Value
            Rights     = $entry.FileSystemRights.ToString()
            Type       = $entry.AccessControlType.ToString()
            Inherited  = $entry.IsInherited
        }
    }
}
```

Get-Acl reads each descriptor. ErrorAction prevents a read failure from stopping the loop. The if statement skips a target that could not be read. The inner loop converts every access entry into a custom object with seven fields. Nothing is written to disk or changed on the system.

```powershell
$broad = @('Everyone', 'Users', 'Authenticated Users')
$rows | Where-Object {
    $trustee = $_.Trustee
    $_.Type -eq 'Allow' -and
    ($broad | Where-Object { $trustee -like "*$_*" })
} | Select-Object Path, Trustee, Rights
```

This filter looks for allow entries whose trustee name contains a broad group name. The variable trustee holds the current row value so the nested pipeline can compare against it. The -like operator accepts wildcards. Adjust the array for your environment. The result is a short list for review.

```powershell
$rows | Where-Object { $_.Type -eq 'Deny' -and $_.Inherited } |
    Select-Object Path, Trustee, Rights
```

This selects inherited deny entries. They deserve review because they come from a parent and may be unexpected.

```powershell
$rows | Group-Object Path | Select-Object Name, Count
```

Group-Object counts entries per path. This confirms that the audit covered each target.

```powershell
Get-Command Get-Acl -Syntax
```

Get-Command prints syntax for Get-Acl so you can confirm parameters before extending the script.

> [!important]+ Safe output
> The script writes only to the console. If you export results, store them in a protected location because descriptors can reveal account names and internal paths.

## 5. Advanced Topics

Registry auditing uses the same script shape with a different property name. Replace FileSystemRights with RegistryRights and use a registry provider path. Test the property name with Get-Member because it differs by object type.

Recursive audits use Get-ChildItem with the Recurse parameter. Limit the scope to a single sensitive directory because a full drive scan is slow. Capture errors for paths that the script cannot read.

Effective access can be approximated with the AccessCheck methods exposed by .NET types, but a full implementation requires careful handling of tokens and generic mapping. For most learning purposes, comparing entries with group membership is sufficient. [[Windows-Security-Descriptors]] explains the underlying model.

Researchers study permission drift after software installation. Installers often add broad entries and fail to remove them. An audit after a major deployment can reveal these changes. Store the report as a baseline for comparison.

## Summary

A permission audit uses Get-Acl to read descriptors and convert entries into structured rows. It is read-only and should flag broad write rights and inherited deny entries. It does not compute effective access and should be paired with careful review.

## Cross-Links

- [[Windows-Security-Descriptors]] defines the descriptor.
- [[DACL-and-ACE-Windows]] explains entry evaluation.
- [[NTFS-Permissions-Windows]] applies the model to files.
- Permission lab: `06-Operating-System-Security/Practical-Labs/Access-Control/Windows-NTFS-Permissions-Lab.md`.

## References

- [Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. 2026. Accessed 2026-11-25.
- [FileSystemAccessRule](https://learn.microsoft.com/en-us/dotnet/api/system.security.accesscontrol.filesystemaccessrule) — Microsoft. 2026. Accessed 2026-11-25.
- [Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. 2026. Accessed 2026-11-25.
- [Group-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/group-object) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
