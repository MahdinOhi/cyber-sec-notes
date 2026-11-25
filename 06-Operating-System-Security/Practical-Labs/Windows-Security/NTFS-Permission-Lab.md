---
title: NTFS Permission Lab
aliases:
  - Windows NTFS Permissions Lab
  - ACL Configuration Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NTFS Permission Lab

> [!info]+ Key idea
>
> NTFS permissions are stored as access control entries in a security descriptor attached to each file and folder. In this lab you create a lab user, grant and remove rights with `icacls`, inspect the resulting access control list with PowerShell, and observe how inheritance flows from a parent folder to its children.

## Title and Objective

This lab is titled "Configuring and auditing NTFS permissions". Its objective is to make discretionary access control visible. You will build a small folder tree, grant a lab user read access, check the effective entries, block inheritance, and restore the original state.

By the end of this lab you will be able to:

1. Explain security descriptors, DACLs, access control entries, and SIDs in simple terms.
2. Read an access control list with `icacls` and `Get-Acl`.
3. Grant and remove rights with explicit, narrow commands.
4. Distinguish inherited entries from explicitly assigned entries.
5. Explain why deny entries and ownership deserve careful review.

The theory behind this lab is in [[NTFS-Permissions]], [[Security-Descriptors]], [[DACL-and-ACE]], and [[Permission-Inheritance]].

## Difficulty

Intermediate. The commands are short, but inheritance and precedence require careful reading.

## Learning Outcomes

After this lab you can create a controlled permission experiment, interpret an `icacls` listing, recognise an inherited entry, and document the effective rights of a user without guessing. You can also explain why broad grants and deny entries are dangerous.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell running as Administrator inside the VM.
- A local user account for testing, created inside the VM.
- Completion of [[Process-Permission-Lab]] is helpful for the access-check model.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `icacls` | Display and modify access control lists | `icacls /?` |
| `Get-Acl` | Read a security descriptor as an object | `Get-Help Get-Acl` |
| `New-LocalUser` | Create a lab-only account | `Get-Command New-LocalUser` |
| `Get-LocalUser` | Confirm the account exists | `Get-LocalUser` |
| `takeown` | Take ownership in the lab if needed | `takeown /?` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Permissions changed only in the VM
>
> Take a snapshot named `ntfs-clean`. Do not change permissions on system folders, profile folders, or shared host drives. Use only the `C:\Lab\NTFS` tree created here. All output shown is illustrative and was not generated in the writing environment; SIDs and account names will differ.

Create the lab folder tree and user:

```powershell
# Purpose: create the lab tree and a dedicated test user.
New-Item -ItemType Directory -Force -Path C:\Lab\NTFS\Parent\Child | Out-Null
Set-Content -Path C:\Lab\NTFS\Parent\Child\data.txt -Value 'lab data'
New-LocalUser -Name 'NtfsLabUser' -Password (ConvertTo-SecureString 'Lab-Only-Password-123' -AsPlainText -Force) -PasswordNeverExpires
Get-LocalUser -Name NtfsLabUser
```

## Initial Configuration

Capture the starting access control list:

```powershell
# Purpose: record the baseline permissions of the lab tree.
Set-Location C:\Lab\NTFS
icacls 'C:\Lab\NTFS\Parent'
icacls 'C:\Lab\NTFS\Parent\Child\data.txt'
(Get-Acl 'C:\Lab\NTFS\Parent\Child\data.txt').Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited |
    Format-Table -AutoSize | Out-File .\acl-before.txt
```

## Safety Requirements

- Make changes only inside `C:\Lab\NTFS`.
- Do not remove the Administrators group's access to the lab tree.
- Verify each change with both `icacls` and `Get-Acl`.
- Restore permissions at the end or rely on the snapshot.
- Treat all SIDs, identifiers, and output rows as illustrative.

## Step-by-Step Procedure

1. Record the baseline access control list for the parent folder and the file.
2. Grant the lab user read access to the file with `icacls` and verify the new entry.
3. Inspect the same entry with `Get-Acl` and note the identity and rights.
4. Confirm that the lab user can read the file with a command run as that user.
5. Remove the grant with `icacls /remove` and verify that the entry disappears.
6. Grant read access on the parent folder and check that the child file inherits it.
7. Use `/inheritance:r` on the child file to remove inherited entries and confirm the change.
8. Read the owner of the file and explain why ownership matters.
9. Restore the baseline permissions or plan to restore the snapshot.
10. Write a short report describing explicit and inherited entries.

## Commands and Scripts

Grant, inspect, and remove rights:

```powershell
# Purpose: grant read access to the lab user and verify it.
icacls 'C:\Lab\NTFS\Parent\Child\data.txt' /grant 'NtfsLabUser:(R)'
icacls 'C:\Lab\NTFS\Parent\Child\data.txt'

# Purpose: read the access control list as objects.
(Get-Acl 'C:\Lab\NTFS\Parent\Child\data.txt').Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited

# Purpose: remove the grant and verify removal.
icacls 'C:\Lab\NTFS\Parent\Child\data.txt' /remove 'NtfsLabUser'
icacls 'C:\Lab\NTFS\Parent\Child\data.txt'
```

Work with inheritance:

```powershell
# Purpose: grant read access on the parent and observe inheritance.
icacls 'C:\Lab\NTFS\Parent' /grant 'NtfsLabUser:(R)'
icacls 'C:\Lab\NTFS\Parent\Child\data.txt'

# Purpose: remove inherited entries from the child file.
icacls 'C:\Lab\NTFS\Parent\Child\data.txt' /inheritance:r
icacls 'C:\Lab\NTFS\Parent\Child\data.txt'

# Purpose: show the owner of the file.
(Get-Acl 'C:\Lab\NTFS\Parent\Child\data.txt').Owner
icacls 'C:\Lab\NTFS\Parent\Child\data.txt' /verify
```

## Expected Output

Illustrative grant verification:

```text
C:\Lab\NTFS\Parent\Child\data.txt NT AUTHORITY\SYSTEM:(I)(F)
                                   BUILTIN\Administrators:(I)(F)
                                   WIN11VM\NtfsLabUser:(R)
```

The `(I)` marker means the entry is inherited from a parent. `(R)` means read, and `(F)` means full control.

Illustrative `Get-Acl` output:

```text
IdentityReference          FileSystemRights AccessControlType IsInherited
-----------------          ---------------- ----------------- -----------
NT AUTHORITY\SYSTEM        FullControl      Allow             True
BUILTIN\Administrators     FullControl      Allow             True
WIN11VM\NtfsLabUser        ReadAndExecute   Allow             False
```

Illustrative removal verification:

```text
C:\Lab\NTFS\Parent\Child\data.txt NT AUTHORITY\SYSTEM:(I)(F)
                                   BUILTIN\Administrators:(I)(F)
```

Illustrative owner output:

```text
WIN11VM\LabUser
```

Illustrative `icacls /verify` output:

```text
Successfully processed 1 files; Failed processing 0 files
```

All identities and counts are examples.

## Technical Explanation

Every NTFS file and folder has a security descriptor. It contains the owner, the primary group, a discretionary access control list, and a system access control list used for auditing. The DACL holds access control entries. Each entry contains a security identifier, an allow or deny type, a set of rights, and inheritance flags.

Windows evaluates a process's access token against the DACL during an access check. The token carries the user SID, group SIDs, and privileges. The access check walks entries in order, accumulating allowed rights and stopping if a deny entry matches. An empty DACL denies everyone, while a missing DACL grants full access, which is why the distinction matters.

Inheritance lets a parent folder pass entries to child objects. An inherited entry is marked `(I)` in `icacls` output and has `IsInherited` set to true in `Get-Acl`. Removing inheritance with `/inheritance:r` strips those entries but leaves explicitly assigned ones. Ownership matters because the owner can change the DACL even when other rights are denied, which is why ownership changes are security-relevant.

```mermaid
flowchart TD
    A["Process access token"] --> B["Target object security descriptor"]
    B --> C["Owner and primary group"]
    B --> D["DACL with access control entries"]
    D --> E{"Deny entry matches?"}
    E -->|"yes"| F["Access denied"]
    E -->|"no"| G["Accumulate allowed rights"]
    G --> H{"Requested rights allowed?"}
    H -->|"yes"| I["Access granted"]
    H -->|"no"| F
```

## Security Analysis

Least privilege on NTFS means granting only the rights a user or service needs. Broad grants such as `Everyone:(F)` on a data folder create opportunities for tampering. Deny entries are powerful and can lock out administrators, so they should be used sparingly and documented. Inheritance is convenient but can silently spread a grant to new files, which is both useful and risky.

An access-control audit should list explicit entries, inherited entries, owners, and any use of generic groups. It should also check for orphaned SIDs from deleted accounts. Detection of change comes from auditing object access through the system access control list, which is covered in [[Windows-Security-Audit-Lab]] and [[Access-Control-Audit-Lab]].

Ownership is often overlooked. A user who owns a file can change its permissions even without being an administrator. The lab shows the owner line so you can see this field in practice. Transferring ownership with `takeown` is a legitimate recovery step but should be limited to lab data.

## Verification

- The lab user appears in the file's access control list after the grant.
- `Get-Acl` shows `IsInherited` as false for the explicitly granted entry.
- `icacls /remove` removes the lab user's entry.
- Granting read on the parent produces an inherited entry on the child file with `(I)`.
- `/inheritance:r` removes inherited entries from the child file.
- The owner line is present and readable.
- `icacls /verify` reports successful processing with zero failures.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| PowerShell misparses `(R)` | Parentheses interpreted by the shell | Quote the whole entry as `'NtfsLabUser:(R)'` |
| `Access denied` on `icacls` | Session not elevated or ownership restricts changes | Run as Administrator inside the VM |
| Inherited entry does not appear | Inheritance flag on the parent entry was not set | Check the parent listing for `(I)(R)` rather than `(R)` |
| User cannot read after grant | The grant applies to a different path | Confirm the exact path in both commands |
| `New-LocalUser` says the account exists | Account created in a previous run | Use the existing account or restore the snapshot |
| `takeown` fails | Missing privilege | Confirm the session is elevated and the path is inside the lab |

## Cleanup

1. Restore the saved access control list or simply restore the VM snapshot.
2. Remove the lab user if you created it: `Remove-LocalUser -Name NtfsLabUser`.
3. Delete `C:\Lab\NTFS`.
4. Shut down the VM and restore the `ntfs-clean` snapshot.

## Review Questions

1. What fields does a security descriptor contain?
2. What does `(I)` mean in `icacls` output?
3. Why can a deny entry be dangerous?
4. Why does ownership matter even when DACL rights are restricted?
5. What is the difference between an empty DACL and a missing DACL?
6. How does a process token participate in an access check?

## References

- [icacls — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft, current. Accessed 2026-11-25.
- [Get-Acl — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft, current. Accessed 2026-11-25.
- [Security descriptors — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft, current. Accessed 2026-11-25.
- [Access control entries — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-entries) — Microsoft, current. Accessed 2026-11-25.
- [NTFS permissions — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3 Access Enforcement](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
