---
title: Discretionary Access Control
aliases:
  - DAC
  - Discretionary Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Discretionary Access Control

> [!info]+ Key idea
>
> Discretionary access control lets the owner of a resource decide who may use it. It is the default model in ordinary Linux and Windows file systems, and its flexibility is also its weakness because owners can grant access too widely.

## Introduction and purpose

Most people first meet access control through a file they own. They decide whether others may read or change it. That decision belongs to the owner, and the operating system enforces it. This is discretionary access control, often shortened to DAC. The word discretionary means the choice is left to the person who controls the object, within the limits the system allows.

DAC is the familiar model behind Linux file modes and Windows discretionary access control lists. It is intuitive, easy to administer at small scale, and matches the way people think about ownership. It also has a well known weakness: a legitimate user can make a poor choice, and a program running as that user can make a choice on the user's behalf. Understanding DAC means understanding both its convenience and its limits.

> [!note]+ Owner versus administrator
>
> In DAC, the owner controls access to an object. An administrator can often override this through a higher authority, but the day-to-day rules come from the owner. This differs from mandatory access control, where a central policy overrides even the owner. See [[MAC]].

## Depth level 1: fundamentals

### The defining property

The defining property of DAC is that the owner can grant and revoke access. If you create a file, you decide who reads it. In Linux, the owner is the user ID stored with the file. In Windows, the owner is a security identifier stored in the security descriptor. Both systems let the owner change the access rules, usually through commands or a graphical tool. See [[Linux-File-Permissions]] and [[NTFS-Permissions]].

### Rights and groups

DAC rules name subjects. A subject can be an individual user or a group. On Linux, the three permission classes are owner, group, and others. On Windows, each access control entry names a user or group security identifier. Groups make the model manageable: instead of listing a hundred users, a rule can name one group.

### Transfer of rights

Many DAC systems allow a subject who holds a right to pass it to another subject. This is called transfer. Linux mode bits do not directly support transfer through a simple operation, but a user who owns a file can change its mode, and POSIX access control lists can be edited by the owner. Windows owners can edit the DACL. This ability to change rights is the source of the classic DAC weakness.

## Depth level 2: technical internals

### Linux DAC internals

A Linux file carries an owner user ID, an owning group ID, and mode bits. When a process opens the file, the kernel compares the process's effective user ID and group list with the file metadata. If the effective user ID matches the owner, the owner triple is used. Otherwise, if any group matches, the group triple is used. Otherwise, the others triple is used. The selected triple must contain the requested right. See [[Linux-UID-and-GID]].

POSIX access control lists extend this with named entries. The kernel checks the most specific matching entry first. This adds flexibility while keeping the same owner-controlled structure. See [[POSIX-ACLs]].

### Windows DAC internals

A Windows securable object has a security descriptor containing a DACL. The DACL holds access control entries, each naming a trustee and a set of rights with an allow or deny type. When a thread requests access, the access check walks the entries in order. A denial stops the check; allowed rights accumulate until all requested rights are present. The result is an access mask attached to the returned handle. See [[DACL-and-ACE]].

### The decision flow

```mermaid
flowchart TD
    A["Subject requests access to object"] --> B["Kernel reads object owner and rules"]
    B --> C["Compare subject identity to owner"]
    C --> D{"Is subject the owner"}
    D -->|Yes| E["Apply owner rights"]
    D -->|No| F["Check group memberships"]
    F --> G{"Group rule matches"}
    G -->|Yes| H["Apply group rights"]
    G -->|No| I["Apply other or default rights"]
    E --> J{"Requested right present"}
    H --> J
    I --> J
    J -->|Yes| K["Allow"]
    J -->|No| L["Deny"]
```

This flow is discretionary because the owner can change the rules at any time. A mandatory layer, if present, runs before or alongside this and can deny an action that DAC would allow. See [[Windows-Mandatory-Integrity-Control]].

## Depth level 3: security analysis

### The Trojan horse problem

The central weakness of DAC is that a program inherits the rights of the user who runs it. Suppose a user has read access to a sensitive file. They run a malicious program that reads the file and writes it to a location the attacker can reach. The operating system sees the user's rights and allows both operations. DAC has no concept of the program's purpose, so it cannot stop the flow. Mandatory controls address this by labelling data and processes and restricting flows between labels. See [[MAC]].

### Accidental over-granting

Owners often grant more access than necessary. A directory made world writable so that a colleague can edit one file gives every user write rights. A Windows DACL that grants a broad group full control creates the same problem. Over-granting is not a bug in DAC; it is a consequence of putting the decision in many hands. Regular audits and default deny settings reduce the risk. See [[Least-Privilege]].

### Privilege creep and stale owners

When an employee changes role, the files they created keep their ownership and their grants. Old rights persist. When an account is deleted, files may be left with an owner that no longer exists, making administration harder. Windows addresses this with administrators who can take ownership; Linux uses root. Periodic review of owners is a standard control.

### Detection

Audit rules should record changes to ownership and permissions, because these are the operations that reshape the matrix. On Linux, watch `chown`, `chmod`, and `setfacl` through the audit subsystem. On Windows, enable auditing of permission changes on sensitive objects and monitor the corresponding Security event IDs. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. The commands modify metadata, so create test files first.

### Linux DAC commands

```bash
# Create a test file in the lab
echo "lab data" > /tmp/dac-demo.txt

# View its current owner, group, and mode
ls -l /tmp/dac-demo.txt

# Allow only the owner to read and write
chmod 600 /tmp/dac-demo.txt

# Add read rights for the owning group using symbolic notation
chmod g+r /tmp/dac-demo.txt

# Change the owning group to an existing lab group
chgrp developers /tmp/dac-demo.txt

# Show the result again
ls -l /tmp/dac-demo.txt
```

- `echo ... > file` writes a short line into a new file.
- `ls -l` shows the mode string and metadata. The first character is the file type, then three groups of three characters.
- `chmod 600` sets owner read and write, with no rights for group or others. The digits are octal: 4 is read, 2 is write, 1 is execute.
- `chmod g+r` adds group read using symbolic notation. `u`, `g`, `o`, and `a` select user, group, others, and all.
- `chgrp developers` changes the owning group. It requires membership in that group or root rights.
- The final `ls -l` verifies the change.

Expected output is a mode string such as `-rw-r-----` after the changes. A common error is "Operation not permitted" if you do not own the file or are not in the target group. These commands change real metadata; keep them inside the lab. See [[Linux-File-Permissions]].

### Windows DAC commands

```powershell
# Create a test file
Set-Content -Path C:\Lab\dac-demo.txt -Value "lab data"

# Show its access entries
Get-Acl -Path C:\Lab\dac-demo.txt | Select-Object -ExpandProperty Access

# Remove inheritance and grant a single user read access
$acl = Get-Acl -Path C:\Lab\dac-demo.txt
$acl.SetAccessRuleProtection($true, $false)
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "LabUser", "Read", "Allow")
$acl.AddAccessRule($rule)
Set-Acl -Path C:\Lab\dac-demo.txt -AclObject $acl
```

- `Set-Content` writes text to a file.
- `Get-Acl` reads the security descriptor. `Select-Object -ExpandProperty Access` prints each entry.
- `SetAccessRuleProtection($true, $false)` removes inherited entries and does not copy them. The first argument blocks inheritance; the second controls whether existing inherited rules are preserved as explicit rules.
- `FileSystemAccessRule` builds an entry with a trustee, rights, and an allow or deny type.
- `AddAccessRule` inserts it, and `Set-Acl` writes the descriptor back.

Expected output is a list of entries. No output means a command succeeded. These operations require ownership or administrative rights. See [[DACL-and-ACE]].

## Depth level 5: advanced topics

### History and evolution

DAC appeared in early time-sharing systems where file owners needed to share selectively. Multics and later Unix made the owner, group, and other model famous. Windows carried the idea forward with security descriptors and DACLs, adding much finer detail. The model's endurance comes from its simplicity: the owner is a natural authority, and the rules are easy to explain.

### DAC in network and cloud systems

File sharing services and cloud storage use a similar pattern. A user creates an object and then shares it with others or makes it public. The same weakness appears: a user can accidentally share a document with everyone. Cloud providers now add mandatory checks, access reviews, and sharing restrictions to compensate. These are the same tradeoffs seen at the operating system level, repeated at a larger scale.

### Combining DAC with mandatory controls

Modern systems layer DAC with mandatory policy. Windows applies integrity levels so that a low integrity process cannot write to a high integrity object even if the DACL allows it. Linux applies SELinux or AppArmor rules that can deny an action the file mode permits. This layering keeps DAC's usability while limiting its worst outcomes. See [[Windows-Integrity-Levels]] and [[SELinux-Architecture]].

### Performance and manageability

DAC checks are fast. Linux selects one triple of bits; Windows walks a list that is usually short. Manageability is good at small scale and poor at large scale, because rights are spread across many objects. A central directory or group policy helps, but the underlying decisions remain local to each object. This is why large organisations supplement DAC with role based and attribute based systems.

## Comparison of DAC with other models

| Property | DAC | MAC | RBAC | ABAC |
|---|---|---|---|---|
| Who decides | Object owner | Central policy | Role administrator | Rule engine |
| Granularity | Per object and user | Per label | Per role | Per attribute |
| Flexibility | High | Low | Medium | Very high |
| Resistance to Trojan horse | Weak | Strong | Medium | Depends on rules |
| Administrative cost | Low initially, high later | High | Medium | High |

## Worked example: sharing a project directory

A small team wants to share a directory on a Linux lab machine. Each member should read every file, but only the file's creator should change it. A pure DAC design uses groups and mode bits.

1. Create a group named project and add the team members to it with `groupadd project` and `usermod -aG project alice`. The `-aG` flags append the user to the named supplementary group without removing other memberships.
2. Create the directory and set its group with `mkdir /srv/project` and `chgrp project /srv/project`.
3. Set the directory mode to 2770 with `chmod 2770 /srv/project`. The leading 2 is the set-group-ID bit, which makes new files inherit the directory's group. See [[SGID]].
4. Set the default mode for new files with a umask of 007 so that files are group readable and writable but not accessible to others. A user can set this in the shell with `umask 007`.
5. Confirm with `ls -ld /srv/project` and `getfacl /srv/project`.

The result uses DAC only. Anyone in the group can read any file, and the owner controls changes. The team could extend this with POSIX access control lists for finer rules. But the design still cannot stop a malicious program run by a team member from reading a file and writing it outside the directory, because the program inherits the member's rights. That limitation is exactly where mandatory control becomes useful.

> [!note]+ Set-group-ID on directories
>
> The set-group-ID bit is a DAC feature with a side effect: it changes group inheritance. On files it also changes how group rights are evaluated, which can be dangerous. Always check which kind of object you are modifying before setting this bit. See [[SGID]].

## Security analysis in depth

The Trojan horse problem deserves a concrete example. Suppose a user named alice has a file containing customer records and also has write access to a public folder. A program she downloads is written to read the customer file and copy it to the public folder. When alice runs the program, its effective identity is alice. The kernel sees nothing unusual: alice may read the first file and write the second. DAC evaluates each operation independently and has no rule about the flow between them. A mandatory policy that labels the customer file at a higher level would deny the write because it lowers the level.

A second issue is transitive trust. If alice grants bob read access to a file and bob grants it to carol, access spreads without alice's direct approval. Some systems restrict this with a rule that a subject may grant only rights it holds and may not grant rights it received from another subject. This is a property of some mandatory models and is rarely available in ordinary DAC.

## Common mistakes and misconceptions

- Assuming a file mode is a complete description of who can access a file. Access control lists and mandatory labels can change the result.
- Believing DAC prevents a malicious program from leaking data the user can read. It does not.
- Forgetting that adding a user to a group changes access to many objects at once.
- Treating the owner as always trustworthy. An owner account can be compromised.

## Summary

Discretionary access control puts the access decision in the owner's hands. Linux implements it with user, group, and other mode bits plus access control lists; Windows implements it with DACL entries in security descriptors. It is simple and flexible but cannot stop a program from misusing its owner's rights. Layering mandatory controls, least privilege, and auditing keeps it safe in practice.

## References

- [Linux kernel documentation: UID and GID](https://www.kernel.org/doc/html/latest/admin-guide/uids-gids.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Discretionary access control](https://learn.microsoft.com/en-us/windows/win32/secauthz/discretionary-access-control) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[MAC]] and [[Access-Control-Matrix]].
