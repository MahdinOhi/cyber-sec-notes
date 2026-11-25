---
title: Permission Failure Troubleshooting
aliases:
  - Permission Denied Lab
  - Access Denied Diagnostics Exercise
tags:
  - operating-system-security
  - troubleshooting
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Permission Failure Troubleshooting

> [!info]+ Key idea
>
> A permission failure is a question about identity, object metadata, and the path between them. In this lab you create controlled denials on Linux and Windows, then work through a checklist that checks identity, path traversal, access control entries, and extra controls such as SELinux or integrity levels.

## Title and Objective

This lab is titled "Diagnosing permission denied and access denied errors". Its objective is to teach a repeatable method. You will create a lab file with restrictive permissions, attempt access as an unprivileged user, collect evidence, and then restore the correct access in each VM.

By the end of this lab you will be able to:

1. Distinguish identity problems from object permission problems.
2. Use `id`, `namei`, and `ls -l` to trace a Linux path access.
3. Use `whoami`, `icacls`, and integrity levels to trace a Windows access check.
4. Recognise when SELinux or mandatory integrity control is the real cause.
5. Fix the smallest setting that restores intended access.

The theory behind this lab is in [[Linux-File-Permissions]], [[Linux-User-Group-Inspection]], [[Windows-Access-Tokens-Sec]], and [[Windows-Integrity-Levels]].

## Difficulty

Intermediate. The failures are simple to create; the skill is avoiding a guess-based fix.

## Learning Outcomes

After this lab you can follow a structured access-denied workflow on both platforms, explain what each diagnostic command proves, choose a minimal fix, and document the root cause rather than only the symptom.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- Ability to create a local unprivileged user in each VM.
- Completion of [[Access-Control-Audit-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `id`, `ls -l`, `namei -l` | Inspect identity and path traversal |
| Linux | `getfacl`, `getenforce`, `ausearch` | Inspect ACL and SELinux state |
| Windows | `whoami /groups`, `icacls`, `Get-Acl` | Inspect token and DACL |
| Windows | `Get-Process -IncludeUserName` | Check process identity |

All tools are native or installed with `sudo apt install acl auditd` inside the Linux VM.

## Lab Environment

> [!warning+] Controlled denial in VMs
>
> Take a snapshot named `permfix-clean` on each VM. Create denial only on lab files under a lab directory. Do not remove your own administrative access to a system directory. All output shown is illustrative and was not generated in the writing environment; names and identifiers will differ.

Create `~/oslabs/perm-lab` on Linux with a lab user, and `C:\Lab\PermLab` on Windows with a lab user.

## Initial Configuration

Create the lab scenarios:

```bash
# Purpose: create a Linux user, directory, and file with restrictive permissions.
sudo useradd -m -s /bin/bash permlabuser 2>/dev/null || true
mkdir -p ~/oslabs/perm-lab/shared
echo 'lab secret text' > ~/oslabs/perm-lab/shared/data.txt
chmod 700 ~/oslabs/perm-lab/shared
chmod 755 ~/oslabs ~/oslabs/perm-lab
id permlabuser
ls -ld ~/oslabs/perm-lab ~/oslabs/perm-lab/shared
```

```powershell
# Purpose: create a Windows user, folder, and file with a restrictive DACL.
New-LocalUser -Name 'PermLabUser' -Password (ConvertTo-SecureString 'Lab-Only-Password-123' -AsPlainText -Force) -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path C:\Lab\PermLab | Out-Null
Set-Content -Path C:\Lab\PermLab\data.txt -Value 'lab secret text'
icacls C:\Lab\PermLab /grant Administrators:(F) /inheritance:r
icacls C:\Lab\PermLab
```

## Safety Requirements

- Work only inside the VM lab directories.
- Do not deny access to the only administrative account.
- Keep a root or elevated session open for repair.
- Do not disable SELinux or mandatory integrity control as a shortcut.
- Treat all sample names and output as illustrative.

## Step-by-Step Procedure

1. Attempt to read the Linux file as `permlabuser` and record the error.
2. Check the user's identity with `id`.
3. Trace every directory in the path with `namei -l` and identify the blocking component.
4. Inspect the file and directory permissions with `ls -l`.
5. If SELinux is enforcing, check `/var/log/audit/audit.log` for a denial related to the attempt.
6. Apply the smallest fix: grant execute on the directory or change the group, then retest.
7. Attempt to read the Windows file as `PermLabUser` and record the error.
8. Check the user's identity and group membership with `whoami /groups`.
9. Inspect the DACL with `icacls` and compare the token with the entries.
10. Grant the narrowest right that restores intended access and retest.

## Commands and Scripts

Linux diagnosis:

```bash
# Purpose: reproduce the failure as an unprivileged user.
sudo -u permlabuser cat ~/oslabs/perm-lab/shared/data.txt

# Purpose: inspect identity and path traversal.
sudo -u permlabuser id
namei -l ~/oslabs/perm-lab/shared/data.txt
ls -l ~/oslabs/perm-lab/shared/data.txt
getfacl ~/oslabs/perm-lab/shared/data.txt 2>/dev/null

# Purpose: check SELinux state and recent denials.
getenforce 2>/dev/null || echo "SELinux not installed"
sudo ausearch -m avc -ts recent 2>/dev/null | tail -n 10

# Purpose: apply a minimal fix and retest.
sudo chmod 755 ~/oslabs/perm-lab/shared
sudo -u permlabuser cat ~/oslabs/perm-lab/shared/data.txt
```

Windows diagnosis:

```powershell
# Purpose: reproduce the failure as an unprivileged user.
runas /user:PermLabUser "type C:\Lab\PermLab\data.txt"

# Purpose: inspect identity and the object DACL.
whoami /groups
icacls C:\Lab\PermLab\data.txt
(Get-Acl C:\Lab\PermLab\data.txt).Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited

# Purpose: grant the narrowest right and retest.
icacls C:\Lab\PermLab\data.txt /grant 'PermLabUser:(R)'
runas /user:PermLabUser "type C:\Lab\PermLab\data.txt"
```

## Expected Output

Illustrative Linux failure:

```text
cat: /home/lab/oslabs/perm-lab/shared/data.txt: Permission denied
```

Illustrative `namei -l` excerpt:

```text
drwxr-xr-x labuser labuser /home
drwxr-xr-x labuser labuser /home/lab
drwxr-xr-x labuser labuser /home/lab/oslabs
drwxr-xr-x labuser labuser /home/lab/oslabs/perm-lab
drwx------ labuser labuser /home/lab/oslabs/perm-lab/shared
-rw-r--r-- labuser labuser /home/lab/oslabs/perm-lab/shared/data.txt
```

The file itself is readable, but the shared directory has mode `700`, so `permlabuser` cannot traverse it. The root cause is the parent directory, not the file.

Illustrative Windows failure:

```text
Access is denied.
```

Illustrative `icacls` output before the fix:

```text
C:\Lab\PermLab\data.txt WIN11VM\Administrators:(F)
                          NT AUTHORITY\SYSTEM:(I)(F)
```

After the narrow grant:

```text
WIN11VM\PermLabUser:(R)
```

## Technical Explanation

Linux access checks involve the process's effective identifiers and the mode bits or ACL of each object in the path. Every directory in the path must have execute permission for the user to traverse it. A readable file behind a non-traversable directory is still unreachable. `namei -l` is valuable because it shows each component with its owner, group, and mode.

Windows access checks compare the process token with the object's DACL. The token contains the user SID, group SIDs, privileges, and integrity level. The DACL contains allow and deny entries with rights and inheritance flags. A deny entry that matches stops the check. A mandatory integrity label can deny access even when the DACL allows it.

Extra controls matter. SELinux can deny an access after the discretionary checks pass. On Windows, an integrity level above the process level can block a write. A structured method checks identity first, then path or DACL, then extra controls, and only then changes a setting.

```mermaid
flowchart TD
    A["Access denied reported"] --> B{"Is the process identity correct?"}
    B -->|"no"| C["Fix user or token"]
    B -->|"yes"| D{"Does path or DACL allow access?"}
    D -->|"no"| E["Grant narrowest required right"]
    D -->|"yes"| F{"Extra control denying access?"}
    F -->|"yes"| G["Investigate SELinux or integrity level"]
    F -->|"no"| H["Check application error handling"]
```

## Security Analysis

The most common mistake is fixing the symptom instead of the cause. Giving full control to everyone makes the error disappear but removes the protection. The right fix grants the minimum right needed and documents why. In the Linux example the fix is directory execute permission for the intended group, not world-readable data.

Denials can be evidence. A denial on a file that should never be accessed may indicate a misconfigured service account or a malicious process. Reviewing audit denials alongside the error helps distinguish a user mistake from a security event. On Windows, repeated access failures may appear in the Security log when object access auditing is enabled.

Some failures are not permission problems. A locked file, a read-only filesystem, a missing parent, or an application bug can produce similar messages. A good diagnostic path rules out each layer before changing rights.

## Verification

- The unprivileged access attempt fails before the fix.
- The Linux path trace identifies the exact blocking directory.
- The Windows DACL listing explains why the user has no access.
- The minimal fix restores access for the intended user only.
- No broad grant such as `777` or `Everyone FullControl` was used.
- The root cause is documented in the lab report.
- Both VMs are restored to clean snapshots.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Linux denial persists after file chmod | Parent directory lacks execute permission | Use `namei -l` and fix the parent |
| SELinux denial not found in audit log | `auditd` not running or denial is recent | Start `auditd` inside the VM and retry |
| Windows grant does not take effect | Deny entry overrides the allow | Inspect the full DACL and remove the incorrect deny in the lab |
| `runas` prompt fails | Credential entry incorrect or account disabled | Use the documented lab password and confirm the account |
| Windows file is locked | Another process holds the file | Close the process inside the VM and retry |
| Fix grants too much access | Broad command used | Remove the grant and apply a narrower one |

## Cleanup

1. Remove the lab users and directories in both VMs.
2. Confirm no broad permissions remain on lab paths.
3. Shut down both VMs and restore the `permfix-clean` snapshots.
4. Keep only the written root-cause notes.

## Review Questions

1. Why can a readable file still be unreachable on Linux?
2. Which command shows each component of a path with its mode?
3. What fields in a Windows token participate in an access check?
4. Why can a DACL allow still result in denial?
5. What is the risk of fixing a denial with full control for everyone?
6. Name one non-permission cause of an access denied message.

## References

- [path_resolution(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/path_resolution.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [namei(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/namei.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [acl(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [icacls — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft, current. Accessed 2026-11-25.
- [Access control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3 Access Enforcement](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
