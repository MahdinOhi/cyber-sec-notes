---
title: Access Control Lists and Security Descriptors
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - access-control-list
  - windows-security
  - posix
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Access Control Lists and Security Descriptors

> [!info]+ Key idea
>
> An access control list attaches a list of allowed subjects to an object. A security descriptor is the Windows structure that holds such lists plus ownership and auditing settings. ACLs are object-centric and remain the basis of filesystem and many resource permissions.

## Introduction

The access control matrix from [[02-Subject-Object-Action-and-Permission]] is too large to store directly. One compression method stores the matrix by column. Each object keeps a list of subjects and their allowed actions. This is an access control list, shortened to ACL.

ACLs are everywhere. Filesystems use them. Network devices use them to filter traffic. Cloud storage buckets use them. Windows uses a richer structure called a security descriptor. Understanding ACLs helps explain both operating system security and application authorization bugs.

> [!note+] ACL vocabulary
>
> An ACL is the list. An access control entry, shortened to ACE, is one line in the list. An ACE names a subject and the rights granted or denied.

## ACL structure

A minimal ACL entry contains:

- A subject identifier, such as a user or group identifier.
- A set of rights, such as read, write, and execute.
- A type, usually allow or deny.
- Optional conditions, such as a time window.

The object stores the ACL. When a subject requests access, the system walks the list and looks for a matching entry. If it finds an allow entry, access is granted. If it finds a deny entry first, access is refused. The exact order rule varies by implementation.

Two design questions matter.

1. Where do deny entries go? Windows evaluates deny entries before allow entries in the same list. Many systems place explicit denies first.
2. What happens when no entry matches? The safe answer is deny by default.

### Access control matrix to ACL

The table below shows the same matrix compressed into ACLs.

| Object | ACL entry 1 | ACL entry 2 |
|---|---|---|
| Document A | alice: read, write | readers: read |
| Document B | bob: read, write | readers: read |
| Printer | alice: print | (none) |

The ACL view makes it easy to answer "who can read Document A?". It makes it harder to answer "what can alice access everywhere?". That question is easier with capability lists or role reports.

## Unix-like permissions

Traditional Unix-like systems store a compact ACL on each file. The mode bits define three subject classes: owner, group, and others. Each class has read, write, and execute bits.

```bash
# Create a synthetic lab file and inspect its mode
mkdir -p /srv/acl-lab
printf 'synthetic report data\n' > /srv/acl-lab/report.txt
chmod 640 /srv/acl-lab/report.txt
ls -l /srv/acl-lab/report.txt
```

Purpose: create a synthetic file and display its permission bits.

Prerequisites: a Linux shell in an isolated lab directory.

Dependencies: standard shell tools. No installation needed.

Explanation: `chmod 640` sets owner read and write, group read, and no access for others. The `ls -l` command prints the mode string. A typical result begins with `-rw-r-----`.

Expected output format: a line containing the mode string, owner, group, size, and name. The exact output depends on the environment. Do not treat shown output as captured evidence.

Common errors: using `chmod 777` to "fix" access, which grants everyone write access. Another error is assuming group membership took effect in an existing shell; a new login may be required.

Security considerations: check for world-writable files and directories with the sticky bit. Use `find` in a lab to list them.

Limitations: the three-class model cannot express complex exceptions. POSIX access control lists extend it.

Testing: create a second synthetic user in the lab and confirm that a group member can read but not write.

### POSIX access control lists

POSIX ACLs add named user and named group entries. They support a mask that limits the effective rights of named entries and the owning group.

```bash
# Grant a synthetic user read access through a POSIX ACL
setfacl -m u:labreader:r /srv/acl-lab/report.txt
getfacl /srv/acl-lab/report.txt
```

Explanation: `setfacl -m u:labreader:r` adds an ACL entry for a synthetic user named `labreader`. `getfacl` displays the ACL, including the mask. The mask caps the effective permissions of named users and groups.

Expected output format: a listing with a `# file:` header, the base entries, and the named user entry.

Common errors: forgetting the mask, which may reduce effective rights below expectations.

Security considerations: ACLs add complexity. Review them during access reviews.

Limitations: ACLs do not express business conditions such as time of day.

## Windows security descriptors

Windows attaches a security descriptor to securable objects. The descriptor contains:

- Owner security identifier, shortened to SID. The owner can change the discretionary ACL.
- Group SID, used by POSIX compatibility subsystems.
- Discretionary access control list, shortened to DACL. It controls access.
- System access control list, shortened to SACL. It controls audit generation.
- Control flags, such as whether the DACL is auto-inherited.

Each ACE in a DACL contains a SID, an access mask, an allow or deny flag, and inheritance flags. Windows evaluates the DACL in order. Microsoft documents that explicit entries take precedence over inherited entries, and deny entries are evaluated before allow entries in many comparisons.

> [!warning]+ Null DACL versus empty DACL
>
> A null DACL means no access control; everyone is allowed. An empty DACL means nobody is allowed. These are opposites. Insecure default permissions notes cover related mistakes in [[24-Insecure-Default-Permissions]].

### Inspecting a security descriptor in PowerShell

Purpose: read the DACL of a synthetic directory in an isolated lab.

Prerequisites: Windows PowerShell with access to a lab directory.

Dependencies: none; the cmdlets are built in.

Installation: create the lab directory before running the command.

```powershell
New-Item -ItemType Directory -Path 'C:\Lab\AclDemo' -Force | Out-Null
$acl = Get-Acl -Path 'C:\Lab\AclDemo'
$acl.Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

Explanation: `Get-Acl` returns the security descriptor. The `Access` property lists the DACL entries. `IdentityReference` names the trustee, `FileSystemRights` names the rights, `AccessControlType` says allow or deny, and `IsInherited` shows whether the entry came from a parent.

Expected output format: a table with one row per ACE.

Common errors: reading the descriptor without rights to do so; confusing the DACL with the SACL. Use `Get-Acl` with appropriate audit privileges for SACL access.

Security considerations: do not remove inherited entries without understanding the parent. Broad rights for `Everyone` or `Users` deserve review.

Limitations: the output shows file system rights, not the full binary descriptor. Advanced work uses .NET classes.

Testing: add a synthetic ACE with a lab account and verify that it appears as expected.

### Inheritance

Windows supports automatic propagation of ACEs from a parent to child objects. Inheritance reduces administration but can spread a broad grant through a whole tree. When reviewing a file, check `IsInherited`. An unexpected inherited grant often explains why a subject still has access after a direct grant was removed.

## ACL evaluation flow

The diagram shows a typical evaluation. The exact precedence rules depend on the platform.

```mermaid
flowchart TD
  A["Subject requests access to object"] --> B["Load object DACL"]
  B --> C["Collect subject SID and group SIDs"]
  C --> D["Check explicit deny entries"]
  D --> E{"Any deny matches"}
  E -- Yes --> F["Deny access"]
  E -- No --> G["Check explicit allow entries"]
  G --> H{"Any allow matches"}
  H -- Yes --> I["Allow access"]
  H -- No --> J["Check inherited entries"]
  J --> K{"Inherited allow matches"}
  K -- Yes --> I
  K -- No --> F
```

Explanation: the flow checks denies first. If no entry matches, the result is deny. That is deny by default. Tools differ in the exact order of inherited entries, so always verify behavior on the target platform.

## Advantages and limitations

Advantages:

- Simple to understand for small object sets.
- Supported by operating systems and storage platforms.
- Fine-grained at the object level.
- Easy to answer "who can access this object?".

Limitations:

- Hard to answer "what can this subject access?" at scale.
- Entries accumulate over time and become unreadable.
- Conditions such as time or location are poorly supported.
- Revocation must reach every object that holds an entry.
- ACLs do not capture business meaning. A grant to "readers" does not say why.

These limitations motivate role-based systems, attribute-based systems, and centralized policy engines. See [[12-Role-Based-Access-Control]], [[13-Attribute-Based-Access-Control]], and [[08-Policy-Engines]].

## Engineering: ACLs in an application

Applications often build their own ACL-like tables. A row names a subject, an object, and an action.

```sql
-- Synthetic application ACL table
CREATE TABLE object_acl (
  object_id   BIGINT NOT NULL,
  subject_id  BIGINT NOT NULL,
  action      TEXT NOT NULL,
  effect      TEXT NOT NULL CHECK (effect IN ('allow', 'deny')),
  granted_on  DATE NOT NULL,
  PRIMARY KEY (object_id, subject_id, action)
);

-- Evaluate a read request with deny precedence.
SELECT CASE
  WHEN EXISTS (
    SELECT 1 FROM object_acl
    WHERE object_id = %(object_id)s
      AND subject_id = ANY(%(subject_ids)s)
      AND action = 'read'
      AND effect = 'deny'
  ) THEN 'deny'
  WHEN EXISTS (
    SELECT 1 FROM object_acl
    WHERE object_id = %(object_id)s
      AND subject_id = ANY(%(subject_ids)s)
      AND action = 'read'
      AND effect = 'allow'
  ) THEN 'allow'
  ELSE 'deny'
END AS decision;
```

Purpose: model an ACL and evaluate a read decision with deny precedence.

Prerequisites: a lab PostgreSQL database. Dependencies: none beyond a database client.

Explanation: the first `EXISTS` checks for any matching deny. The second checks for an allow. The `ELSE` clause denies when nothing matches. `subject_ids` should include the subject and all groups from the trusted security context, never values from the client.

Expected output format: a single `decision` column with `allow` or `deny`.

Common errors: allowing when no row matches; including client-supplied group names; forgetting group expansion.

Security considerations: restrict write access to the ACL table to administrators. Log every change.

Limitations: the table does not model inheritance or conditions. Add them only if a business rule needs them.

Testing: insert synthetic allow and deny rows. Assert that deny wins when both exist, and that no rows produce deny.

## Summary

An ACL attaches allowed subjects to an object. One entry is an ACE. Unix-like systems use compact mode bits plus optional POSIX ACLs. Windows uses security descriptors with owner, DACL, SACL, and control flags. Deny entries are commonly evaluated before allow entries, and no match means deny. ACLs answer object-centric questions well but scale poorly for subject-centric reports and business conditions. Use them where the platform supports them, keep them small, review inherited grants, and centralize application ACL decisions in code that can be tested.

## Historical Background

Access control lists grew out of early time-sharing systems. When several users shared one machine, the operating system needed a way to record which files each user could read. The straightforward answer was to attach a list to each file. That design survives in Unix-like systems, Windows, and network devices.

Windows security descriptors add structure to the same idea. A descriptor bundles the owner, the discretionary list, the system audit list, and control flags. This bundling makes ownership and auditing first-class parts of the object rather than separate databases.

## Windows ACE Evaluation in Detail

Windows evaluates access with a defined order. Explicit entries are considered before inherited entries. Within a set of explicit entries, deny entries are evaluated before allow entries in common comparisons. The requested access mask is checked against each entry. Access is granted only when all requested rights are allowed.

The interaction between deny and allow is subtle. A deny entry that matches one requested right can block the whole request. This is why a broad deny entry can break an application even when an allow entry appears later.

Inheritance flags determine how entries propagate. An entry may apply to the object only, to child objects, to child containers, or to both. An inherited grant can appear on thousands of files. Reviewing a single file without checking `IsInherited` can miss the source of access.

> [!warning]+ Null and empty lists
>
> A null DACL allows everyone. An empty DACL allows nobody. Tools may display both as blank. Confirm the control flags before drawing conclusions.

## POSIX ACL Details

A POSIX access control list extends mode bits with named users, named groups, and a mask. The mask limits the effective permissions of named entries and the owning group. When applying an ACL, always check the mask afterward. A restrictive mask can silently remove the rights you intended to grant.

Default ACLs apply to new child objects. They are useful for collaboration directories. They also spread broad grants automatically. Audit default ACLs on shared directories.

## Comparison of ACL Implementations

| Platform | Entry model | Deny support | Inheritance | Conditions |
|---|---|---|---|---|
| Unix mode bits | owner, group, others | No | Directory defaults | None |
| POSIX ACL | named users and groups | No | Default ACL | Mask only |
| Windows DACL | SID with allow or deny | Yes | Inheritance flags | Limited |
| Application ACL table | subject and effect | Usually | Rare | Custom |

## Common Mistakes and Misconceptions

Mistake one: granting rights to a broad group when a named subject would do. Groups are convenient but hard to audit.

Mistake two: removing a direct grant but ignoring inherited entries. The subject keeps access.

Mistake three: using numeric modes without understanding the mask.

Mistake four: treating an ACL as a business policy. ACLs say nothing about why access exists.

Mistake five: exposing ACL configuration to end users without review. Users may grant access that violates policy.

## Review Questions

1. What is the difference between an ACL and an ACE?
2. How does a Windows DACL differ from a security descriptor?
3. What does the POSIX mask do?
4. Why are inherited grants important during review?
5. What is the difference between a null DACL and an empty DACL?
6. Why do ACLs scale poorly for subject-centric reports?

## Additional Practical Example: ACL Change Audit Query

```sql
-- Synthetic ACL change log query
SELECT object_id, actor_id, change_type, changed_on
FROM acl_change
WHERE changed_on > CURRENT_DATE - 7
ORDER BY changed_on DESC;
```

Explanation: the query lists recent ACL changes. Purpose: detect unexpected grants.

Expected output format: rows with object, actor, type, and time.

Security considerations: restrict the query to administrators. Do not expose object contents.

Limitations: the query does not explain why a change occurred. Require a reason field at grant time.

Testing: insert synthetic changes and confirm the result set.

## References

- [Microsoft Learn: Access control](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Order of ACEs in a DACL](https://learn.microsoft.com/en-us/windows/win32/secauthz/order-of-aces-in-a-dacl) — Microsoft. Accessed 2026-11-27.
- [Linux man page: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [Linux man page: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [CWE-732: Incorrect Permission Assignment for Critical Resource](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-27.
