---
title: Permissions and Policies
aliases:
  - Permissions and Policies
  - Access Rules
tags:
  - operating-system-security
  - access-control
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Permissions and Policies

> [!info]+ Key idea
>
> A permission is a single allowed action on a resource; a policy is the complete set of permissions and rules that governs a system. Operating systems store policies as metadata attached to objects and as rules held by the kernel, then consult them on every access.

## Introduction and purpose

When you save a file, the operating system does not guess whether that action is allowed. It reads a rule and follows it. That rule might be simple, such as a file mode that says only the owner may write. It might be complex, such as a corporate policy that allows access only during working hours from a managed device. In both cases the rule is a permission or a collection of permissions.

The word permission often means a single grant, while policy means the overall rule set. Keeping the two ideas separate helps you reason clearly. Permissions are the atoms; policies are the molecules. A policy engine is the part of the system that evaluates permissions to reach a decision.

> [!note]+ Mechanism and policy again
>
> The kernel provides the mechanism that checks rules; administrators provide the policy. This separation is a deliberate design goal. It means you can change who may read a file without changing the kernel code that performs the check. See [[Access-Control-Fundamentals]].

## Depth level 1: fundamentals

### What a permission states

A permission is a three-part statement: a subject, an operation, and an object. Read it as "subject S may perform operation O on object X." A policy is a set of such statements plus any rules for combining them, such as "deny overrides allow."

### Allow, deny, and absence of a rule

Systems differ in what happens when no rule matches. A default allow system permits the action unless a rule forbids it. A default deny system forbids the action unless a rule permits it. Security-conscious systems prefer default deny because a missing or mistaken rule fails closed rather than open. See [[Default-Deny]].

### Permissions versus rights

People use the words loosely, but a useful distinction exists. A right is an action that the system recognises, such as read or write. A permission is the assignment of that right to a subject. Windows uses the word right in "access right" and "user right" with slightly different meanings. A user right is a system-wide privilege such as logging on interactively, while an access right applies to a specific object. See [[User-Rights-Assignment]].

### Groups make policies manageable

Assigning permissions to each user separately does not scale. Groups solve this. A subject belongs to one or more groups, and the policy grants rights to groups. Adding a user to a group grants all the group's rights in one step. Both Linux and Windows rely heavily on groups. See [[Linux-Users-and-Groups]].

## Depth level 2: technical internals

### Where Linux stores permissions

For ordinary files, Linux stores an owner user ID, an owner group ID, and a set of mode bits. The mode bits are divided into three triples: owner, group, and others. Each triple has read, write, and execute bits. The kernel chooses one triple based on the process credentials and the file's owner and group. See [[Linux-File-Permissions]].

Access control lists extend this model by attaching a list of named user and group entries to a file. A process may also carry capabilities, which are permissions not tied to an object. For example, the capability to bind a privileged port is a property of the process rather than of a file. See [[POSIX-ACLs]] and [[Linux-Capabilities]].

### Where Windows stores permissions

Windows attaches a security descriptor to each securable object. The descriptor contains a discretionary access control list (DACL), which is an ordered list of access control entries (ACEs). Each ACE either allows or denies a set of access rights to a security identifier. The kernel walks the DACL in order until the requested rights are all granted or a denial stops the check. See [[DACL-and-ACE]].

### The policy evaluation flow

The diagram below shows a generic evaluation. The kernel gathers the subject's attributes, gathers the object's rules, applies any mandatory constraints, then decides. Both Linux and Windows follow this shape.

```mermaid
flowchart TD
    A["Request arrives at kernel"] --> B["Collect subject attributes"]
    B --> C["Collect object policy metadata"]
    C --> D{"Mandatory policy present"}
    D -->|Yes| E["Apply mandatory level check"]
    D -->|No| F["Evaluate discretionary entries"]
    E --> G{"Mandatory check passed"}
    G -->|No| Z["Deny"]
    G -->|Yes| F
    F --> H{"Entries grant all requested rights"}
    H -->|Yes| I["Allow"]
    H -->|No| Z
    I --> J["Emit audit event if policy requires"]
    Z --> J
```

Mandatory checks come first because they override discretionary grants. On Windows this is the integrity level check; on Linux with SELinux or AppArmor it is the security module check. A discretionary grant cannot overcome a mandatory denial. See [[Windows-Mandatory-Integrity-Control]].

### Policy order matters on Windows

A DACL is evaluated in order. A deny entry placed before an allow entry can cancel a later grant. Microsoft documents a preferred order: explicit denies, explicit allows, inherited denies, inherited allows. Misordered entries are a common cause of surprising results. Linux mode bits have no ordering concept, which makes them simpler but less expressive.

## Depth level 3: security analysis

### Overly broad grants

The most common policy weakness is a grant that is wider than needed. A file made world-writable, a group with too many members, or a role that includes an administrative right all create paths for abuse. Attackers look for these broad grants after gaining a foothold. Regular permission audits are the defence. See [[Access-Control-Auditing]].

### Policy conflicts

When rules disagree, the resolution rule matters. Windows uses explicit deny precedence in practice because of ordering. Some systems state that any denial wins regardless of order. Ambiguity leads to mistakes. Document your resolution rule and test it with a small lab.

### Stale policy and caching

Kernels cache access decisions for speed. When policy changes, caches must be refreshed. Windows tokens are snapshots of group membership taken at logon; adding a user to a group does not change an existing token until the user logs on again. Linux resolves group membership more dynamically in many paths, but set-user-ID programs and cached credentials create similar effects. The practical lesson is to restart a session after a group change. See [[Windows-Access-Tokens]].

### Privilege creep

Over time, users collect group memberships and rights they no longer need. This is privilege creep. It widens the damage a compromised account can cause. Periodic recertification, where a manager confirms each right, is the standard control.

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine for the following commands.

### Linux permission inspection and change

```bash
# Show mode bits, owner, and group for a file
ls -l /etc/hosts

# Change the mode of a local test file to owner read and write only
chmod 600 ./test.txt

# Add the write bit for the owning group
chmod g+w ./test.txt

# Change the owning group of a test file
chgrp developers ./test.txt
```

- `ls -l` prints a long listing. The ten leading characters show the file type and the three permission triples.
- `chmod 600` sets the mode using octal notation. The digit 6 means read plus write, and 0 means no rights. The three digits map to owner, group, and others.
- `chmod g+w` uses symbolic notation. `g` selects the group, `+` adds, and `w` is write. Other letters are `u` for user, `o` for others, and `a` for all.
- `chgrp developers` changes the owning group. You must be a member of the target group or have root rights.

Expected output for `ls -l` is a single line with a mode string and metadata. `chmod` and `chgrp` normally print nothing on success. A common error is "Operation not permitted" when you do not own the file. These commands change real metadata, so use them only on files you created in the lab.

### Windows permission inspection and change

```powershell
# Show the access control list of a test file
Get-Acl -Path C:\Lab\test.txt | Format-List

# Grant a user read rights on a test file
$acl = Get-Acl -Path C:\Lab\test.txt
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "LabUser", "Read", "Allow")
$acl.AddAccessRule($rule)
Set-Acl -Path C:\Lab\test.txt -AclObject $acl
```

- `Get-Acl` reads the security descriptor. `Format-List` displays all properties in a vertical list.
- `New-Object System.Security.AccessControl.FileSystemAccessRule` builds an ACE. The three arguments are the trustee name, the access rights, and the allow or deny type.
- `AddAccessRule` inserts the ACE into the in-memory list.
- `Set-Acl` writes the modified list back to the file.

The variables `$acl` and `$rule` hold objects in the current PowerShell session. This script requires write access to the file's DACL, which usually means you are the owner or an administrator. Run it only on a file you created in the lab. Expected output is nothing on success; add `Get-Acl ... | Format-List` again to verify the new entry appears.

## Depth level 5: advanced topics

### Policy languages

Large systems express policy in dedicated languages. SELinux uses a policy language that declares types and rules. Windows Group Policy stores settings in a structured format that the operating system applies at logon. Cloud providers use JSON policy documents. Each language trades expressiveness for difficulty of analysis. A very expressive policy can be hard to prove correct, which is why researchers build policy analysis tools. See [[SELinux-Policy]].

### Formal verification of policies

For high-assurance systems, teams use formal methods to prove properties such as "no subject can both read and write this object." This requires a mathematical model of the policy and a proof checker. It is expensive but valuable in safety-critical and high-security environments. Most commercial systems rely on testing and review instead.

### Policy in distributed systems

A distributed system must carry policy across machines. Identity providers issue signed tokens that contain attributes or roles. Each service checks the token locally. This avoids a central bottleneck but means every service must interpret policy the same way. Standard claim formats and careful validation are essential. See `11-Identity-and-Access-Management/` in this vault.

### Performance of policy evaluation

A complex policy costs more to evaluate. Windows walks a DACL linearly, so a very long list slows access checks. Linux security modules use caches keyed by security labels. Designers keep hot paths short and cache decisions where policy changes are rare. The tradeoff between expressiveness and speed is a constant theme in access-control design.

## Comparing permission representations

Each operating system chooses a different structure for the same idea. The table below summarises the common representations you will meet.

| Representation | Where it lives | Granularity | Main advantage | Main limitation |
|---|---|---|---|---|
| Mode bits | File metadata on Unix | Three classes per file | Fast and simple | Cannot name many users |
| POSIX ACL | Extended file attribute | Named users and groups | More precise than mode bits | Tool support varies |
| DACL with ACEs | Windows security descriptor | Per trustee and per right | Very expressive | Order dependent |
| Capability | Process credential on Linux | Single privileged action | Fine grained, no object needed | Hard to audit widely |
| Policy label | Security module on Linux | Label on subject and object | Mandatory enforcement | Requires a policy |
| User right | Windows security policy | System-wide action | Central control | Broad scope |

A well-designed system uses several of these together. For example, a Linux server may rely on mode bits for most files, POSIX ACLs for a shared project directory, capabilities for a network service, and a mandatory policy label for sensitive data. Each layer answers a different question, and an attacker must satisfy all of them.

> [!important]+ Complexity grows quietly
>
> Every added representation increases the number of places a mistake can hide. When you add a new mechanism, document where it sits in the decision order and how it interacts with existing grants. Undocumented layers are a frequent source of real-world authorization bugs.

## Inheritance and delegation

Policies rarely apply to a single isolated object. Files live in folders, folders live in folders, and rights often flow downward. Understanding inheritance prevents surprises.

On Windows, a security descriptor can contain inherited access control entries. When you create a new file in a folder, the file receives entries copied from the parent folder and marked as inherited. Changing the parent's entries can, depending on the propagation flags, update children. The benefit is consistency; the risk is that a broad change at the top silently affects thousands of objects. See [[Permission-Inheritance]].

Linux file systems do not inherit mode bits in the same automatic way. A new file gets its mode from the creating process and a value called the umask (a bitmask that removes rights from newly created files). Directories can carry default access control lists that new children inherit. The mechanism is different but the goal is the same: reduce repetitive configuration.

Delegation is the practice of giving another party the authority to grant rights. Windows supports delegation through group policy and administrative groups. Active Directory lets an administrator delegate control of an organisational unit to a specific user. Linux systems commonly delegate through sudo rules that allow a user to run a command as another account. See [[Sudo-Architecture]].

> [!warning]+ Delegation compounds mistakes
>
> A delegated administrator who can grant rights can create a new path to power that the original administrator never intended. Auditing delegated authority, not only direct rights, is essential. Review who can change policy, not just who can use resources.

## Common mistakes and misconceptions

- Assuming default allow is harmless. A missing rule then becomes an open door.
- Placing a Windows deny entry after an allow entry and expecting the deny to win.
- Forgetting that group changes may need a new logon session to take effect.
- Giving a role more rights than the job needs, then relying on training instead of policy.

## Summary

Permissions are individual grants; policies are complete rule sets. Linux stores them as mode bits, access control lists, and capabilities. Windows stores them in security descriptors and evaluates DACL entries in order. Mandatory checks override discretionary grants. Prefer default deny, keep grants narrow, document delegation, and audit policy changes regularly so that a small grant never becomes a wide opening.

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Access control lists](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Order of ACEs in a DACL](https://learn.microsoft.com/en-us/windows/win32/secauthz/order-of-aces-in-a-dacl) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Access-Control-Fundamentals]]
