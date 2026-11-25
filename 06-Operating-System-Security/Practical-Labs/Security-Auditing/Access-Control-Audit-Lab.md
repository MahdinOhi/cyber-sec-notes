---
title: Access Control Audit Lab
aliases:
  - Cross Platform Access Control Audit
  - Permission Audit Exercise
tags:
  - operating-system-security
  - security-auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control Audit Lab

> [!info]+ Key idea
>
> Access control auditing asks who can reach which object and why. In this lab you audit both a Linux VM and a Windows VM with the same method: list subjects, list objects, inspect grants, compare with an approved model, and record exceptions.

## Title and Objective

This lab is titled "Auditing access control on Linux and Windows". Its objective is to teach a platform-neutral method and then apply it with native tools. You will inspect privileged accounts, file permissions, special permission bits, and process credentials on Linux, then inspect accounts, group membership, and DACLs on Windows.

By the end of this lab you will be able to:

1. Describe the subject-object-review model of an access control audit.
2. List privileged accounts and risky permission grants on Linux.
3. List privileged groups and access control entries on Windows.
4. Compare observed grants with an approved access-control policy.
5. Explain why inheritance and group nesting complicate audits.

The theory behind this lab is in [[Access-Control-Auditing]], [[Linux-Permission-Audit-Script]], and [[Windows-Permission-Audit-PS]].

## Difficulty

Intermediate to advanced. The lab spans two operating systems and requires careful comparison.

## Learning Outcomes

After this lab you can run a consistent access-control audit on both platforms, explain the equivalent concepts of UID, SID, group, and DACL, recognise inherited and explicit grants, and document exceptions with evidence rather than assumptions.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- Bash and PowerShell available in the respective VMs.
- Completion of the process permission and NTFS permission labs in this chapter is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `id`, `getent`, `find` | Inspect identities and permission bits |
| Linux | `getfacl`, `getcap` | Inspect ACLs and file capabilities |
| Linux | `sudo -l` | Show a user's effective sudo rights |
| Windows | `Get-LocalUser`, `Get-LocalGroupMember` | Inspect identities and group membership |
| Windows | `icacls`, `Get-Acl` | Inspect DACL entries and inheritance |

All tools are native or installed with `sudo apt install acl libcap2-bin` inside the Linux VM.

## Lab Environment

> [!warning+] Read-only audit in two VMs
>
> Take a snapshot named `accessaudit-clean` on each VM before starting. Do not change permissions or group membership during the audit. Do not copy real account data out of the VMs. All output shown is illustrative and was not generated in the writing environment; identifiers and names will differ.

Create `~/oslabs/access-audit` on Linux and `C:\Lab\AccessAudit` on Windows for your notes.

## Initial Configuration

Prepare both workspaces:

```bash
# Purpose: prepare the Linux audit directory and confirm tools.
mkdir -p ~/oslabs/access-audit
cd ~/oslabs/access-audit
id
command -v getfacl
command -v getcap
```

```powershell
# Purpose: prepare the Windows audit directory and confirm tools.
New-Item -ItemType Directory -Force -Path C:\Lab\AccessAudit | Out-Null
Set-Location C:\Lab\AccessAudit
Get-LocalUser | Select-Object -First 3 Name, Enabled
Get-Command icacls
```

## Safety Requirements

- Use both VMs only; do not audit the host.
- Keep all commands read-only.
- Do not record passwords or hashes.
- Mark findings that need role context as review.
- Treat all sample names, SIDs, and identifiers as illustrative.

## Step-by-Step Procedure

1. Define a simple approved model for the lab: only the named administrator accounts may hold full privilege, and lab data is readable by the local lab users only.
2. On Linux, list all accounts with UID zero and all accounts with an empty password field.
3. On Linux, list set-user-ID files, world-writable files, file capabilities, and POSIX ACLs in the lab scope.
4. On Linux, run `sudo -l` as a lab user and record which commands are allowed.
5. On Windows, list members of the Administrators group and any disabled accounts that remain members.
6. On Windows, read the DACL of a lab folder and note explicit versus inherited entries.
7. Compare each observed grant with the approved model.
8. Write a side-by-side table mapping Linux and Windows concepts.
9. Choose one exception and describe a safe remediation path.
10. Remove notes containing sensitive names during cleanup.

## Commands and Scripts

Linux audit commands:

```bash
# Purpose: list privileged accounts and empty password fields.
awk -F: '$3 == 0 {print $1}' /etc/passwd
sudo awk -F: '($2 == "") {print $1}' /etc/shadow

# Purpose: list special permission bits in the lab and system paths.
find /usr/bin /usr/sbin ~/oslabs -xdev \( -perm -4000 -o -perm -0002 \) -print 2>/dev/null

# Purpose: list file capabilities and POSIX ACLs.
getcap -r /usr/bin 2>/dev/null | head -n 20
getfacl ~/oslabs/access-audit 2>/dev/null

# Purpose: show effective sudo rights for the current account.
sudo -l
```

Windows audit commands:

```powershell
# Purpose: list privileged group members and disabled accounts.
Get-LocalGroupMember -Group Administrators | Select-Object Name, PrincipalSource
Get-LocalUser | Where-Object Enabled -eq $false | Select-Object Name, Enabled

# Purpose: read access control entries for a lab folder.
icacls C:\Lab\AccessAudit
(Get-Acl C:\Lab\AccessAudit).Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited

# Purpose: check for generic group grants.
(Get-Acl C:\Lab\AccessAudit).Access |
    Where-Object IdentityReference -match 'Everyone|Users|Authenticated' |
    Select-Object IdentityReference, FileSystemRights
```

## Expected Output

Illustrative Linux output:

```text
root
labadmin
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/ping cap_net_raw+ep
```

Illustrative Windows output:

```text
Name                    PrincipalSource
----                    ---------------
WIN11VM\LabAdmin        Local
WIN11VM\LabUser         Local
```

```text
IdentityReference       FileSystemRights AccessControlType IsInherited
-----------------       ---------------- ----------------- -----------
NT AUTHORITY\SYSTEM     FullControl      Allow             True
BUILTIN\Administrators  FullControl      Allow             True
WIN11VM\LabUser         ReadAndExecute   Allow             False
```

Concept mapping:

| Idea | Linux | Windows |
|---|---|---|
| Identity | UID and GID | SID and account name |
| Group | /etc/group membership | Group membership in token |
| Object permission | mode bits, ACL, capabilities | DACL entries and integrity label |
| Elevated identity | effective UID or capabilities | elevated token and integrity level |
| Inheritance | default ACL and parent directory | inherited ACE with `IsInherited` |

All names and identifiers are examples.

## Technical Explanation

An access-control audit has three steps. First, identify the subjects: users, groups, and processes that can request access. Second, identify the objects: files, folders, devices, and services that hold value. Third, inspect the rules that connect them and compare with an approved policy. The same structure applies on Linux and Windows even though the data structures differ.

Linux stores account data in `/etc/passwd` and `/etc/shadow`, group data in `/etc/group`, and permission bits in file metadata. Additional controls include POSIX ACLs and file capabilities. A process's effective UID and capability set decide what it can do, which is why `sudo -l` and `getcap` are part of the audit.

Windows stores account and group data in the local SAM database or directory services. Each securable object has a security descriptor whose DACL lists allow and deny entries. A process token carries the user SID, group SIDs, privileges, and integrity level. Inheritance propagates entries from a parent folder unless it is explicitly blocked.

```mermaid
flowchart TD
    A["Define approved access model"] --> B["Identify subjects"]
    A --> C["Identify objects"]
    B --> D["Inspect grants on each platform"]
    C --> D
    D --> E["Compare with approved model"]
    E --> F["Record pass, exception, or review"]
```

## Security Analysis

The value of a cross-platform audit is a consistent way of thinking. A privileged account on Linux and a member of the Windows Administrators group play similar roles. A set-user-ID binary and an auto-elevating Windows application both deserve scrutiny. Inheritance on NTFS and default ACLs on Linux both spread grants to new objects.

Audits frequently find stale access. A user who changed roles may remain in a privileged group. A project folder may retain an ACL entry for a former contractor. A service account may have a capability it no longer needs. Each is a candidate for removal, but removal must follow change control because an unknown dependency may exist.

Evidence quality matters. Mode bits and DACLs show configured rights, not effective rights after all group memberships and integrity checks. Group nesting and domain membership can grant access that a local listing does not show. Where possible, verify with an actual access attempt from a test account in the lab.

## Verification

- Privileged accounts on both platforms are listed and compared with the approved model.
- Special permission bits and capabilities on Linux are recorded.
- Sudo rights for a lab user are recorded.
- Windows DACL entries are listed with inheritance flags.
- Generic group grants are checked explicitly.
- The concept mapping table is complete.
- Each exception has evidence and a proposed remediation.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `getfacl: command not found` | ACL tools not installed | Install `acl` inside the Linux VM |
| `getcap` shows no capabilities | Old kernel or filesystem limitation | Record as not observed and use the VM ext4 filesystem |
| `sudo -l` asks for a password | Policy requires authentication | Use the lab password or note the prompt as expected |
| `Get-LocalGroupMember` shows domain principals | VM joined to a domain | Record the source column and include domain review |
| DACL has no `IsInherited` value | Object uses a different provider | Inspect with `icacls` and note the difference |
| Output feels too large | Audit scope too broad | Limit Linux searches to lab and system binary paths |

## Cleanup

1. Delete the Linux notes: `rm -rf ~/oslabs/access-audit`.
2. Delete the Windows notes: `Remove-Item -Recurse -Force C:\Lab\AccessAudit`.
3. Confirm no settings were changed in either VM.
4. Shut down both VMs and restore their `accessaudit-clean` snapshots.

## Review Questions

1. What are the three steps of a subject-object access-control audit?
2. Which Linux fields correspond to a Windows SID?
3. Why do set-user-ID binaries and file capabilities both matter?
4. How does NTFS inheritance complicate a Windows audit?
5. Give one example of stale access and how to remediate it safely.
6. Why can configured rights differ from effective rights?

## References

- [Access control — NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
- [acl(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [icacls — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft, current. Accessed 2026-11-25.
- [Get-LocalGroupMember — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember) — Microsoft, current. Accessed 2026-11-25.
- [CIS Benchmarks — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks) — CIS, current. Accessed 2026-11-25.
