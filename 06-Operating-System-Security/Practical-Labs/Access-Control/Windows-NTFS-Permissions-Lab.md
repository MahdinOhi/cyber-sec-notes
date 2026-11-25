---
title: Windows NTFS Permissions Lab
aliases:
  - Windows NTFS Permissions Lab
  - NTFS ACL Lab
tags:
  - operating-system-security
  - access-control
  - windows
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows NTFS Permissions Lab

> [!info]+ Key idea
>
> NTFS stores access rules as a security descriptor on each file and folder. This lab runs in a disposable Windows virtual machine and shows how to read and set those rules with PowerShell, how inheritance works, and how effective access is calculated.

## Title and Objective

This lab is called Windows NTFS Permissions Lab. The objective is to understand NTFS discretionary access control in a Windows 11 or Server 2022 evaluation virtual machine. You will create a test folder, inspect its security descriptor, grant and deny rights to a test user, and verify the effective access. You will not change permissions on any system folder or on the host.

The theory behind this lab is in [[NTFS-Permissions]], [[Security-Descriptors]], [[DACL-and-ACE]], and [[Permission-Inheritance]]. It parallels [[Linux-Permissions-Lab]].

## Difficulty

Intermediate. You need basic PowerShell familiarity. Windows access control is taught from first principles here, so no prior Windows internals knowledge is assumed.

## Learning Outcomes

After you finish this lab you can:

1. Explain the role of a security descriptor, a DACL, and an ACE.
2. Read the access rules of a folder with `Get-Acl` and interpret the output.
3. Grant and deny rights with `icacls` and with PowerShell.
4. Explain how inheritance flows from a parent folder to child objects.
5. Determine the effective access of a test user with `icacls` and `Get-Acl`.

## Prerequisites

- A Windows 11 or Server 2022 evaluation virtual machine named `ntfs-vm` with a checkpoint named `ntfs-clean`.
- PowerShell 7 or Windows PowerShell 5.1 with administrative rights inside the VM.
- A local test user account created for this lab.
- The concept notes [[Windows-SIDs]] and [[NTFS-Permissions]].

## Required Tools

- One Windows 11 or Server 2022 evaluation virtual machine, `ntfs-vm`.
- PowerShell with the `Get-Acl`, `Set-Acl`, and `New-Item` cmdlets.
- The `icacls` and `whoami` command-line tools, included with Windows.
- A hypervisor with checkpoint support.
- A local test account named `LabTestUser` created in the VM.

## Lab Environment

You work in `C:\Lab NTFS` inside the VM. The folder contains only files you create. The VM is isolated and needs no network access. Create the `ntfs-clean` checkpoint before you begin. All rights are granted to the artificial local account `LabTestUser`.

The diagram shows how Windows builds the effective access from the entries of a discretionary access control list.

```mermaid
flowchart TD
    A["Process requests access to a file"] --> B["Kernel reads the security descriptor"]
    B --> C["Check explicit deny ACEs"]
    B --> D["Check inherited ACEs"]
    B --> E["Check explicit allow ACEs"]
    C --> F["Any deny match blocks access"]
    D --> G["Allow ACEs accumulate rights"]
    E --> G
    F --> H["Access denied"]
    G --> I["Access granted"]
```

Deny entries are evaluated before allow entries, which is why a deny can override a broad allow.

## Initial Configuration

Open PowerShell as Administrator inside the VM, then create the workspace and the test user.

```powershell
# Purpose: create an isolated workspace and confirm the current identity.
New-Item -ItemType Directory -Path "C:\Lab NTFS" -Force | Out-Null
Set-Location "C:\Lab NTFS"
whoami

# Purpose: create a throwaway local account for access tests.
$secure = Read-Host -AsSecureString "Enter a lab-only password"
New-LocalUser -Name "LabTestUser" -Password $secure -AccountNeverExpires
Get-LocalUser -Name "LabTestUser"
```

`New-Item` creates the directory and `-Force` avoids an error if it exists. `Set-Location` changes the working directory. `Read-Host -AsSecureString` reads a password without showing it, and `New-LocalUser` creates the account. These steps need an elevated PowerShell session.

If `New-LocalUser` reports that the account exists, remove it with `Remove-LocalUser -Name LabTestUser` and repeat. If `whoami` does not show an administrator context, start PowerShell with Run as Administrator.

## Safety Requirements

> [!warning]+ Isolated Windows VM only
>
> Work only inside `ntfs-vm` and only in `C:\Lab NTFS`. Never change permissions on `C:\Windows`, `C:\Program Files`, or user profile folders. Never apply these changes on the host. Create the `ntfs-clean` checkpoint before the first permission change.

- Use only the local test account `LabTestUser` in rules.
- Do not deny rights to your own administrative account.
- Keep the elevated PowerShell window open in case a change blocks access to the test folder.
- If the VM becomes unusable, restore the checkpoint instead of repairing the host.

## Step-by-Step Procedure

1. Create the workspace and test user as shown above.
2. Create a file named `report.txt` in the workspace.
3. Read the current ACL with `Get-Acl` and list the access rules.
4. Read the same ACL with `icacls` and compare the two views.
5. Grant `LabTestUser` read access with `icacls` and verify with `Get-Acl`.
6. Add a deny entry for write access and verify that it appears first in the rule list.
7. Log in as `LabTestUser` or use `runas` and try to read and write the file.
8. Create a subfolder and observe inherited entries with `icacls`.
9. Break inheritance with `icacls /inheritance:r` and compare the child ACL.
10. Remove the test account and folder, then restore the checkpoint.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `Get-Acl -Path PATH` | Read a security descriptor | `-Path` selects the object | User with read rights | `Path`, `Owner`, `Access` fields listing identities and rights |
| `(Get-Acl PATH).Access` | List only the access rules | None | User | A table with IdentityReference, AccessControlType, and FileSystemRights |
| `icacls PATH` | Show or change ACLs from the command line | `/grant`, `/deny`, `/remove`, `/inheritance:r` | Owner or administrator | `processed file: ...` and `Successfully processed 1 files` |
| `icacls PATH /grant LabTestUser:(R)` | Grant read access | `R` read, `M` modify, `F` full, `W` write | Owner or administrator | Success message |
| `icacls PATH /deny LabTestUser:(W)` | Deny write access | `(W)` write right | Owner or administrator | Success message |
| `icacls PATH /remove LabTestUser` | Remove all entries for a user | `/remove` removes explicit entries | Owner or administrator | Success message |
| `icacls PATH /inheritance:r` | Remove inherited entries | `:r` removes inheritance | Owner or administrator | Success message |
| `Get-LocalUser -Name LabTestUser` | Confirm the test account | `-Name` filters | Administrator | Account fields including Enabled |
| `whoami` | Show the current identity | None | User | `ntfs-vm\labadmin` or similar |

A PowerShell script can display the access rules in a compact form. Save it as `C:\Lab NTFS\show-acl.ps1`.

```powershell
# Purpose: print each access rule of a file in a compact readable form.
# Authorized lab use only, inside ntfs-vm.
param([Parameter(Mandatory=$true)][string]$Path)
$acl = Get-Acl -Path $Path
Write-Output "Owner: $($acl.Owner)"
Write-Output "Path:  $($acl.Path)"
foreach ($rule in $acl.Access) {
    $line = "{0} | {1} | {2} | inherited={3}" -f `
        $rule.IdentityReference, $rule.AccessControlType, `
        $rule.FileSystemRights, $rule.IsInherited
    Write-Output $line
}
```

Run it with `.\show-acl.ps1 -Path "C:\Lab NTFS\report.txt"`. The `Get-Acl` cmdlet returns a `DirectorySecurity` or `FileSecurity` object whose `Access` property holds the ACEs. The backtick at the end of a line continues the PowerShell statement.

## Expected Output

Illustrative output of `icacls` on a newly created file:

```text
C:\Lab NTFS\report.txt NTFS-AUTHORITY\SYSTEM:(I)(F)
                       BUILTIN\Administrators:(I)(F)
                       labadmin:(I)(F)
                       Authenticated Users:(I)(RX)
Successfully processed 1 files; Failed processing 0 files
```

The `(I)` marks an inherited entry. `F` means full control and `RX` means read and execute. Illustrative output after granting and denying to the test user:

```text
C:\Lab NTFS\report.txt NTFS-Vm\LabTestUser:(D,W)
                       NTFS-Vm\LabTestUser:(R)
                       NTFS-AUTHORITY\SYSTEM:(I)(F)
                       BUILTIN\Administrators:(I)(F)
```

The deny entry is listed first, which reflects the Windows rule that denies are placed ahead of allows. Illustrative PowerShell table from `Get-Acl`:

```text
IdentityReference        AccessControlType FileSystemRights IsInherited
-----------------        ----------------- ---------------- -----------
NTFS-Vm\LabTestUser      Deny              WriteData               False
NTFS-Vm\LabTestUser      Allow             ReadAndExecute          False
```

Machine names and account identifiers in this output are illustrative and will differ in your VM.

## Technical Explanation

NTFS attaches a security descriptor to every file and directory. A security descriptor contains the owner, the primary group, a discretionary access control list, and a system access control list used for auditing. The DACL is the list that decides access. Each entry is an access control entry, or ACE. An ACE names a security identifier, or SID, an allow or deny type, a set of rights, and inheritance flags.

When a process opens a file, the Windows kernel builds an access check from the thread's access token. It walks the DACL in order. Deny ACEs that match the token block the request. Allow ACEs that match accumulate the requested rights. If all requested rights are granted, access succeeds. If any requested right remains or a deny matches, access fails. This is why an explicit deny of write can override an allow of full control.

Inheritance reduces administration. A parent folder can carry ACEs marked to propagate to child files and folders. When you create a child, the kernel copies those inherited ACEs into the child's DACL. The `icacls` output marks them with `(I)`. Breaking inheritance with `/inheritance:r` removes them but keeps explicit entries.

PowerShell's `Get-Acl` exposes the same structure as an object. The `IdentityReference` shows the account, `AccessControlType` shows allow or deny, `FileSystemRights` lists the rights, and `IsInherited` shows whether the entry came from a parent. The `icacls` tool is a command-line alternative that is often faster for bulk changes.

## Security Analysis

NTFS permissions implement discretionary access control with fine-grained rights. The main design risk is that broad allow entries accumulate. Granting full control to a group such as Authenticated Users gives every account in the domain access. A deny entry is powerful but can be confusing, because it can lock out a user who also has an allow through another group. Prefer narrow allows over denies where possible.

Inheritance is both helpful and risky. It propagates good settings automatically, but it can also push an overly broad rule into hundreds of files. A common finding is a writable folder inside a web root where the application account can rewrite its own code. Auditing uses `icacls` in recursive mode and reviews entries for broad identities such as Everyone, Users, and Authenticated Users.

Detection uses the system access control list with auditing enabled. Once a SACL audits file access, failed or successful access attempts appear in the Windows Security event log as event 4663. This gives evidence of who touched a sensitive file; see [[Event-Log-Analysis-Lab]] in the Windows Security practical labs.

Mitigation follows least privilege and regular review. Use groups rather than individual users, avoid full control except for administrators, and check effective access after changes. A limitation is that NTFS permissions apply only on NTFS volumes; copying files to FAT or exFAT drops them. Moving files within a volume usually preserves them, while copying across volumes may not.

## Verification

- `Get-Acl -Path "C:\Lab NTFS\report.txt"` shows the owner and the access rules you changed.
- `icacls "C:\Lab NTFS\report.txt"` shows the deny entry before the allow entry.
- As `LabTestUser`, reading `report.txt` succeeds and writing fails after the deny is set.
- A child created in a subfolder shows `(I)` inherited entries in `icacls`.
- After `icacls /inheritance:r`, the child no longer shows `(I)` entries.
- After `icacls /remove LabTestUser`, no entry for that account remains in `Get-Acl`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Get-Acl` shows only inherited entries | No explicit rule was added yet | Use `icacls /grant` to add one |
| A deny does not seem to take effect | The user also has rights through a group token | Inspect all matching entries and remember denies win |
| `Access is denied` on `icacls` | The session is not elevated | Start PowerShell as Administrator |
| Inherited entries remain after `/inheritance:r` | The command was run on a parent, not the child | Run it on the object whose inheritance you want to break |
| `New-LocalUser` fails | Account name already exists | Remove the account with `Remove-LocalUser` and repeat |
| The test account cannot log in interactively | Local policy restricts logon | Use `runas` or a sign-out and sign-in rather than changing policy |

## Cleanup

1. Remove all test entries with `icacls "C:\Lab NTFS\report.txt" /remove LabTestUser`.
2. Delete the workspace with `Remove-Item -Recurse -Force "C:\Lab NTFS"`.
3. Remove the test account with `Remove-LocalUser -Name LabTestUser`.
4. Confirm no `LabTestUser` entries remain with `Get-LocalUser`.
5. Shut down `ntfs-vm` and restore the `ntfs-clean` checkpoint.

## Review Questions

1. What four pieces of information does a security descriptor contain?
2. Why are deny ACEs evaluated before allow ACEs?
3. What does the `(I)` marker in `icacls` output mean?
4. Why is a broad allow to Authenticated Users risky?
5. What happens to NTFS permissions when a file is copied to a FAT volume?

## References

- [NTFS File System permissions — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights), current. Accessed 2026-11-25.
- [Security Descriptors — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors), current. Accessed 2026-11-25.
- [How Access Control Works — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-an-object), current. Accessed 2026-11-25.
- [icacls — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls), current. Accessed 2026-11-25.
- [Get-Acl — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl), current. Accessed 2026-11-25.
- [Access Control Lists — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, Access Control family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
