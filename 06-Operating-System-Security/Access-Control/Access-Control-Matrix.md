---
title: Access Control Matrix
aliases:
  - Access Control Matrix
  - ACM
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control Matrix

> [!info]+ Key idea
>
> An access-control matrix is a table with one row per subject and one column per object, where each cell lists the rights that subject has on that object. It is the simplest complete way to describe every permission in a system, and both access control lists and capability lists are compact ways to store it.

## Introduction and purpose

If you wanted to describe every permission in a system in one picture, you would draw a grid. Down the left side you would list every subject. Across the top you would list every object. In each cell you would write what that subject may do to that object. That grid is an access-control matrix. It is a model, not a file that an operating system literally keeps, but it is the clearest mental tool for reasoning about rights.

The matrix is valuable because it exposes two different ways to store the same information. You can read it by column, which gives you the list of subjects allowed to touch one object. You can also read it by row, which gives you the list of objects one subject may touch. These two views are the access control list and the capability list, and understanding their relationship explains a great deal about Linux and Windows design.

> [!note]+ Origin of the idea
>
> The matrix model was formalised in the 1970s by Butler Lampson and extended by Graham and Denning. It remains the foundation of textbook access-control theory. See the references at the end of this note.

## Depth level 1: fundamentals

### Structure of the matrix

A matrix has three parts: subjects, objects, and rights. Subjects are the active entities, objects are the resources, and rights are the operations listed in the cells. A right is written as a short letter or word, such as r for read, w for write, x for execute, and o for own.

Consider a small lab with two users, alice and bob, and two files, report.txt and payroll.txt. The matrix might look like this.

| Subject / Object | report.txt | payroll.txt |
|---|---|---|
| alice | r, w, o | r |
| bob | r | none |
| backup service | r | r |

Every cell answers a precise question. The cell for bob and payroll.txt is empty, so bob has no rights on that file. The cell for alice and report.txt includes own, which means alice can change the permissions on that file.

### What the matrix does not show

The matrix is a snapshot. It does not describe how rights are added or removed, and it does not show rules that depend on time or context. It also does not represent groups directly; a group membership is usually expanded into the individual subjects before the matrix is drawn. These limitations are why real systems use the matrix as a conceptual tool rather than a stored table.

### Why study it

Once you can draw a matrix, you can answer difficult questions. Who can write to a sensitive file? Read down a column. What can this compromised service account reach? Read across a row. If you remove a right, which other rights depended on it? Compare matrices before and after. This habit is central to permission audits. See [[Access-Control-Auditing]].

## Depth level 2: technical internals

### Column view: access control lists

When you store the matrix by column, each object keeps a list of the subjects that may access it. This is an access control list (ACL). Windows security descriptors use this approach: the DACL is a list of entries, each naming a security identifier and the rights granted. Linux POSIX ACLs do the same for files. See [[DACL-and-ACE]] and [[POSIX-ACLs]].

The ACL view is natural when the object owner controls access. It answers "who may use my file?" directly, which matches the discretionary model. The cost is that finding everything a subject can reach requires scanning every object.

### Row view: capability lists

When you store the matrix by row, each subject keeps a list of the objects and rights it holds. This is a capability list. A capability is an unforgeable token that names an object and a right. Linux capabilities are a related but simpler idea: they grant named privileges such as changing the system clock, without naming an object. See [[Linux-Capabilities]] and [[Capability-Based-Access-Control]].

The capability view is natural for least privilege, because you can hand out only the specific tokens a program needs. The cost is revocation: if a capability has been copied, taking it back from one holder may not remove it from others.

### How the two views relate

```mermaid
flowchart TD
    A["Access control matrix"] --> B["Read by column"]
    A --> C["Read by row"]
    B --> D["Access control list stored with object"]
    C --> E["Capability list stored with subject"]
    D --> F["Windows DACL and Linux POSIX ACL"]
    E --> G["Capability tokens and file descriptors"]
    F --> H["Kernel compares subject attributes to object list"]
    G --> I["Kernel checks subject holds required token"]
```

The diagram shows that the two storage strategies are not different policies. They are different physical layouts of the same logical table. A system can even mix them: a file descriptor is effectively a capability obtained after an ACL check at open time.

### Sparse matrices and efficiency

In a realistic system the matrix is enormous and mostly empty. Ten thousand users and a million files produce ten billion cells, yet a user may touch only a few thousand files. Storing the full matrix would be wasteful. Systems store only the non-empty cells, grouped either by object or by subject. This is why ACLs and capabilities are practical: they are compressed representations of a sparse matrix.

Kernel caches add another layer. Windows caches the results of access checks so that repeated opens of the same object by the same token do not walk the DACL every time. Linux security modules cache label decisions. When policy changes, these caches must be invalidated or stale rights would persist. See [[Permissions-and-Policies]].

## Depth level 3: security analysis

### Matrix expansion

A common failure is that the matrix grows larger than intended. Users accumulate group memberships, objects inherit broad rules, and temporary grants become permanent. The result is a subject with far more rights than its role requires. This is privilege creep. Regular comparison of the intended matrix to the actual one is the defence. See [[Least-Privilege]].

### Confused deputy in matrix terms

A confused deputy is a subject with rights that another subject borrows. In matrix terms, the attacker's row is small, but the deputy's row is large. The attacker tricks the deputy into performing an operation using the deputy's row. The fix is for the deputy to check the original caller's row before acting. See [[Subjects-and-Objects]].

### Revocation problems

Removing a right is easy in an ACL view: edit one object's list. It is harder in a capability view if the capability may have been copied. Designers address this with indirect objects, short-lived capabilities, or a central registry that can be consulted at check time. Windows handles revocation partly through tokens: changing a user's group membership affects future logon sessions, but an existing token keeps its old rights. See [[Windows-Access-Tokens]].

### Detection through matrix diffing

An effective audit technique is to snapshot the matrix at two times and compare. On Linux, collect user and group lists plus file modes and ACLs. On Windows, collect token memberships and DACLs. A diff that shows a new right for a service account deserves investigation. This turns a huge abstract table into a practical detection tool. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. All commands are read-only.

### Building a small matrix on Linux

```bash
# List all users with a real home directory
awk -F: '$6 !~ /^\/(nonexistent|usr\/sbin\/nologin)/ {print $1, $3}' /etc/passwd

# Show the mode, owner, and group for files in a lab directory
find /opt/lab -maxdepth 2 -type f -exec ls -l {} \;

# Show POSIX ACLs on those files
getfacl -R /opt/lab
```

- `awk -F:` splits each line of `/etc/passwd` on the colon separator. `$6` is the home directory field and `$3` is the user ID. The condition filters out system accounts. See [[etc-passwd]].
- `find /opt/lab -maxdepth 2 -type f` lists files up to two directory levels deep. `-exec ls -l {} \;` runs `ls -l` on each result.
- `getfacl -R` prints access control lists recursively. The `-R` flag walks subdirectories. If the command is missing, install the `acl` package.

Expected output is a list of users and a set of file listings with modes and ACL entries. Fields such as `user::rw-` show the owner rights in ACL form. No special rights are needed to read most lab files, but `getfacl` on protected files may be denied.

### Building a small matrix on Windows

```powershell
# List local users and their enabled state
Get-LocalUser | Select-Object Name, Enabled

# Show access entries for a lab folder
(Get-Acl -Path C:\Lab).Access | Select-Object IdentityReference, FileSystemRights, AccessControlType
```

- `Get-LocalUser` lists local accounts. `Select-Object Name, Enabled` prints two columns.
- `Get-Acl -Path C:\Lab` reads the folder's security descriptor. `.Access` selects the list of entries. `Select-Object` prints the identity, rights, and allow or deny type for each.

Expected output is a table of users and a table of access entries such as `BUILTIN\Users` with `ReadAndExecute` and `Allow`. Reading ACLs requires read rights on the object. Both commands are read-only. See [[NTFS-Permissions]].

## Depth level 5: advanced topics

### Historical development

Lampson's 1974 paper on protection introduced the matrix as a way to separate policy from mechanism. Graham and Denning later described rules for changing the matrix, which became the basis of discretionary models. The Harrison-Ruzzo-Ullman model studied whether a system could ever grant a right to an unauthorised subject and proved that the general question is undecidable. This result explains why real systems rely on simple, constrained rules rather than unrestricted grant operations.

### Relationship to the reference monitor

The matrix describes what is allowed. The reference monitor is the mechanism that enforces it. For the model to hold, every access must reach the monitor, the monitor must be tamperproof, and it must be small enough to be verified. Operating systems approximate this ideal through kernel-mode checks and system call interfaces. See [[Reference-Monitor]].

### Matrix models in modern systems

Cloud policies are effectively matrices over identities, resources, and conditions. Role based systems compress the matrix by inserting roles between users and rights. Attribute based systems replace explicit cells with rules evaluated at decision time, which produces a virtual matrix that changes with context. See [[RBAC]] and [[ABAC]].

### Limitations and research

The matrix cannot express continuous state, such as a right that expires after ten minutes, without adding conditions. Researchers extend it with temporal and contextual dimensions. It also struggles with groups and inheritance unless those are expanded. Keep the model as a thinking aid and use the concrete structures when you need exact answers.

## Comparison with other representations

| Representation | Stored with | Best question | Main cost |
|---|---|---|---|
| Full matrix | Abstract model | Everything at once | Too large to store |
| Access control list | Object | Who may use this object | Subject-wide queries are slow |
| Capability list | Subject | What may this subject do | Revocation is difficult |
| Role assignment | Directory | What power does this role hold | Role explosion |
| Attribute rule | Policy engine | Should this request be allowed | Harder to prove correct |

## Rights and transformations

Early matrix models also define operations that change the matrix itself. These are the rules by which rights are granted and removed.

| Operation | Meaning | Real-world analogue |
|---|---|---|
| grant | Add a right to a cell | Give a user read access to a file |
| revoke | Remove a right from a cell | Remove a user from a group |
| transfer | Give a right you hold to another subject | Share a file with a colleague |
| own | Allow a subject to change rights on an object | File owner changing mode bits |

The distinction between transfer and grant matters. A transfer lets a subject pass on a right it already has, which can spread access without any administrator's involvement. Discretionary systems permit this, which is why a Trojan horse (a program that misuses its rights) can leak data. Mandatory systems restrict transfer to prevent this flow. See [[DAC]] and [[MAC]].

Researchers proved that deciding whether an arbitrary sequence of such operations can ever grant a forbidden right is undecidable in the general case. This is one reason practical systems use narrow, fixed rules: they give up generality in exchange for predictability.

## Case study: auditing one subject's row

Suppose a service account named backup is compromised. The quickest way to assess the damage is to read that account's row of the matrix. On Linux, you would collect its group memberships with `id backup`, its sudo rules with `sudo -l -U backup`, its capabilities with `getpcaps` on its processes, and the files it can read based on ownership and modes. On Windows, you would collect the account's group SIDs, its privileges from a token, and the objects whose DACLs name it.

The result is a concrete list of what the attacker could reach. It is usually larger than expected, because service accounts tend to accumulate rights over years. The remediation follows directly: remove unneeded group memberships, narrow sudo rules, drop capabilities, and tighten DACLs. Repeating the audit afterwards produces a new matrix row that you can compare with the first. This cycle of snapshot, compare, and tighten is the practical use of the model. See [[Access-Control-Auditing]] and [[Least-Privilege]].

## Common mistakes and misconceptions

- Treating the matrix as a file that the kernel reads. It is a model.
- Forgetting that groups are expanded into individual subjects when you draw the matrix.
- Assuming a capability can always be revoked by deleting one copy.
- Missing that a file descriptor is itself a small capability.

## Summary

The access-control matrix is a grid of subjects, objects, and rights. Reading it by column gives access control lists; reading it by row gives capability lists. Real systems store only the non-empty cells and add caches. The model is the clearest way to ask who can reach what and is the basis for permission audits.

## References

- [Lampson, B. W. — Protection (1974)](https://doi.org/10.1145/362248.362275) — ACM. Accessed 2026-11-25.
- [Microsoft Learn: Access control lists](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists) — Microsoft. Accessed 2026-11-25.
- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Access-Control-Matrix]] related reading: [[Capability-Based-Access-Control]], [[POSIX-ACLs]].
