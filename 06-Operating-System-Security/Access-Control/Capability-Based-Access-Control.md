---
title: Capability Based Access Control
aliases:
  - Capability-Based Access Control
  - Capability Based Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capability Based Access Control

> [!info]+ Key idea
>
> In capability based access control, possession of an unforgeable token is the authority to act. The system does not ask who you are; it asks whether you hold the capability for the object and operation. File descriptors and open handles are everyday examples of this idea.

## Introduction and purpose

An access control list answers "who may use this object" by looking at the object. A capability based system answers a different question: "what authority does this request carry?" The authority is a token called a capability. The token names an object and a set of rights, and it cannot be forged or guessed. If you hold it, you may use it; if you do not, you may not.

This model has a strong connection to least privilege. Instead of giving a program all the rights of its user, you give it only the capabilities it needs. A program that can read one file cannot even name another file, so a bug in that program cannot reach beyond its small world. Capability thinking has influenced modern systems including Linux file descriptors, Windows handles, and browser sandbox designs.

> [!note]+ Capability versus permission
>
> A permission is a rule stored with an object. A capability is a token held by a subject. They are two views of the same access-control matrix, as explained in [[Access-Control-Matrix]]. See also [[Linux-Capabilities]], which are a related but narrower feature.

## Depth level 1: fundamentals

### What makes a capability

A capability must be unforgeable. If a subject could invent one, the model would collapse. Systems ensure this by keeping capabilities in kernel-managed tables and giving user programs only an index or handle into the table. A program can use the handle but cannot fabricate a new one, because the kernel validates it.

### Capabilities as names

In a pure capability system, the capability is the only way to name an object. There is no global path name that bypasses it. This is a powerful property: if a program does not hold a capability, the object is not merely protected, it is invisible. Modern systems are not pure, since path names and global identifiers still exist, but capability principles are applied where isolation matters.

### Ambient authority

Ambient authority is power that a program has simply because of who it is, without holding a specific token. In a user ID based system, a running program has ambient authority over everything its user can access. Capability systems try to reduce ambient authority. This is the main security advantage of the model.

## Depth level 2: technical internals

### File descriptors as capabilities

On Linux, opening a file returns a file descriptor. The descriptor is an index into a per-process table maintained by the kernel. Later reads and writes use the descriptor. The kernel checks that the descriptor is valid and that the operation matches the rights granted at open time. A program cannot guess a valid descriptor for a file it never opened, because the table is private to the process. See [[Linux-File-Permissions]].

This has two consequences. First, the permission check happens once, at open time, which is efficient. Second, the operation is bound to the object, which closes a time-of-check to time-of-use gap: even if the file is renamed, the descriptor still refers to the same underlying object. See [[Complete-Mediation]].

### Windows handles as capabilities

Windows returns a handle after a successful access check. The handle carries an access mask that records the granted rights. The object manager validates handles on each use. A process can duplicate a handle to another process, which is how capability transfer works in practice. The duplicate has the same rights unless a restricted form is used. See [[Windows-Access-Tokens]].

### Linux capabilities versus capability systems

Linux capabilities are named privileges such as the ability to bind a low port or change the system clock. They are attached to process credentials, not to objects, so they are a list of ambient authorities rather than unforgeable object tokens. They are useful because they let a process do one privileged operation without full root rights. See [[Linux-Capabilities]] for the full mechanism.

```mermaid
flowchart TD
    A["Program requests access to object"] --> B["Kernel performs policy check"]
    B --> C{"Check passed"}
    C -->|No| D["Return error and no token"]
    C -->|Yes| E["Create capability token in kernel table"]
    E --> F["Return handle or descriptor to program"]
    F --> G["Program uses token for later operations"]
    G --> H["Kernel validates token and granted rights"]
```

### Revocation

The main difficulty in capability systems is revocation. If a capability can be copied, taking it back from one holder does not remove it from others. Designers solve this with indirect capabilities: the token points to a kernel object that can be invalidated centrally. Windows handles and Linux descriptors have this property because the kernel table can be altered. Short lifetimes and explicit close operations also limit exposure.

## Depth level 3: security analysis

### Least authority by construction

A capability system limits damage naturally. If a component holds only the capability to read one file, a bug in that component can only read that file. It cannot name another file even by accident. This is stronger than a permissions system where the component could name many files but is merely told not to open them. Sandboxes and plugin systems use this idea. See [[Application-Sandboxing]].

### Token leakage

If a capability token leaks, the attacker gains the authority it represents. Handles can be leaked through inheritance, duplication, or vulnerabilities that expose memory. Defensive practice is to close unused descriptors and handles, avoid passing them unnecessarily, and use restricted tokens where possible. A process should drop capabilities it no longer needs. See [[Least-Privilege]].

### Confused deputy avoided

A confused deputy arises when a privileged program acts for an untrusted caller without checking. In a capability design, the deputy can simply require the caller to pass the capability for the target object. If the caller does not hold it, the operation fails. The authority travels explicitly with the request rather than being inferred from identity. See [[Subjects-and-Objects]].

### Detection

Auditing capability use is harder than auditing named objects because the token may not have a human readable name. Systems log the object identity at the moment the capability is created, then track operations by descriptor. On Linux, audit rules can watch system calls that create descriptors. On Windows, handle creation can be traced with tools such as Sysmon in a lab. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

All commands are read-only and run in a disposable Linux lab.

### Inspecting open descriptors

```bash
# List open file descriptors for the current shell
ls -l /proc/$$/fd

# Show the capabilities of a specific process
getpcaps $$

# Count open descriptors for a process
ls /proc/$$/fd | wc -l
```

- `/proc/$$/fd` is a directory of symbolic links representing open descriptors. `$$` is the shell process ID.
- `ls -l` resolves the links and shows which files the descriptors refer to. Common entries are 0, 1, and 2 for standard input, output, and error.
- `getpcaps $$` prints the Linux capabilities of the shell. If absent, install `libcap2-bin`.
- `wc -l` counts lines, giving the number of open descriptors.

Expected output is a list of descriptors and targets. You will see links to `/dev/null`, a terminal, or files opened by the shell. No special rights are needed to inspect your own process. See [[Process-Credentials-Linux]].

### Windows handle inspection

```powershell
# Show the current process and a count of its handles
$proc = Get-Process -Id $PID
$proc.ProcessName
$proc.HandleCount
```

- `Get-Process -Id $PID` retrieves the current PowerShell process. `$PID` is a built-in variable holding its ID.
- `.ProcessName` prints the name.
- `.HandleCount` prints the number of handles the process currently holds.

Expected output is a name and an integer. The value changes as the process opens and closes objects. Reading process information needs no elevation. See `05-Process-Security/` in this vault for deeper process inspection.

## Depth level 5: advanced topics

### Historical capability systems

Research systems such as Hydra, CAP, and Eros explored pure capability designs. They demonstrated strong isolation but also showed practical difficulties: revocation, user interfaces, and compatibility with existing software. The ideas survived in modified form in modern operating systems and languages. Capability based languages use references as capabilities and rely on type systems to prevent forgery.

### Capabilities in browsers and mobile systems

Web browsers treat certain objects as capabilities. A reference to a window or a file handle granted to a page cannot be guessed by another page. Mobile operating systems use similar patterns: an application receives a limited token for a specific file chosen by the user, rather than broad storage access. This is capability thinking applied at the application layer.

### Relation to software fault isolation

Sandboxing combines capability restrictions with memory isolation. A sandboxed component has a small capability set and a restricted address space. Even if a memory bug is exploited, the attacker cannot reach resources outside the sandbox. See [[Application-Sandboxing]] and `04-Memory-Protection/` in this vault.

### Limitations

Capability systems require careful management of token lifetime. They also struggle with policies that depend on global state, such as a rule that all access stops at a certain time, because the authority is distributed in tokens. Most practical systems therefore combine capabilities with central policy checks. The combination gives both fine grained isolation and manageability.

## Worked example: passing a limited handle

A parent process opens a file with read only rights and creates a child process. Instead of giving the child its full token, the parent duplicates only the read handle to the child. The child can now read that file but cannot write it, and it cannot open other files using the parent's identity if the child's token is restricted. This pattern is used by browsers and service managers to confine workers. The parent closes its own copy when finished. If the child is compromised, the damage is limited to reading one file. See [[Windows-Access-Tokens]] for the token mechanics.

## Comparison of access models

| Model | Authority location | Revocation | Least privilege | Common example |
|---|---|---|---|---|
| ACL based | Stored with object | Easy | Moderate | Windows DACL |
| Capability based | Held by subject | Harder | Strong | File descriptors |
| Role based | Assigned to user | Easy | Moderate | Directory roles |
| Attribute based | Evaluated at runtime | Easy | Strong | Policy engine |

## Design patterns for capability systems

Capability systems use a few recurring patterns that are worth naming explicitly.

- Facades. A wrapper object exposes only a subset of the underlying object's operations. A program receives the facade capability, so it cannot reach the hidden methods even though they exist. This is a practical way to grant least authority without editing the underlying object.
- Sealing. A sealed capability cannot be inspected or copied by the holder. The holder can invoke it but cannot pass it on in a modified form. Sealing prevents privilege amplification.
- Attenuation. A capability is narrowed before being passed to a less trusted component. A token that allows read and write is attenuated to read only for a child process. This is how a broker gives a worker just enough authority.
- Revocation indirection. The capability names a kernel managed indirection object that can be invalidated centrally. Linux descriptors and Windows handles follow this pattern, which is why revocation is possible even though capabilities can be copied.

These patterns appear in operating systems, programming languages, and browsers. Recognising them helps you evaluate a design without reading every line of code.

## Comparison with access control list design

The choice between capability and list based control has practical consequences.

| Question | Capability view | Access control list view |
|---|---|---|
| Who may use this object | Requires scanning subjects | Read the object's list |
| What may this subject do | Read the subject's tokens | Requires scanning objects |
| Add a right | Pass a token | Edit one object |
| Revoke a right | Invalidating copies is hard | Edit one object |
| Least privilege | Natural | Requires careful rules |
| Audit | Token creation must be logged | Object list is visible |

Neither view is strictly better. Capability systems excel at least privilege and at defeating confused deputy problems. List systems excel at revocation and at answering who can reach a sensitive object. Practical operating systems combine them: a list check creates a descriptor or handle, which then acts as a capability for later operations. See [[Access-Control-Matrix]].

## Reviewing a capability design

When you evaluate a system that claims to use capabilities, ask specific questions. What is the smallest unit of authority, and can it be attenuated? If the only token available grants full control of an object, the design has not gained much. Can a holder copy the token, and if so, how is revocation handled? Copyable tokens without an indirection point cannot be recalled reliably. Is there ambient authority, meaning power the component has without holding a token? If so, a bug can use that power even when the component was given a narrow capability. How are tokens created and audited? A token minted without logging hides the moment authority was granted.

Apply these questions to a familiar example. A file descriptor is a capability that can be attenuated by opening with fewer rights, is copyable through duplication, can be revoked by closing or invalidating the kernel table entry, has no ambient authority for a fresh process, and is logged when created through an open audit rule. It scores well on most questions. A Unix user ID, by contrast, carries broad ambient authority and cannot be attenuated per object. This comparison explains why descriptors are used for confinement and user IDs are not.

## Common mistakes and misconceptions

- Confusing Linux capabilities with object capabilities. Linux capabilities are named privileges in credentials.
- Assuming a capability can always be revoked by deleting one copy.
- Forgetting to close unused descriptors or handles, which leaves authority exposed.
- Believing a capability based system has no identity checks at all. Identity is still used to create the capability.

## Summary

Capability based access control makes possession of an unforgeable token the authority to act. File descriptors and Windows handles are practical examples. The model supports least privilege and defeats confused deputy problems because authority travels with the request. Revocation and global policy are the main challenges, so real systems combine capabilities with central checks.

## References

- [Levy, H. M. — Capability-Based Computer Systems (1984)](https://homes.cs.washington.edu/~levy/capabook/) — Digital Press. Accessed 2026-11-25.
- [Linux kernel documentation: file descriptors](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Handles and objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/handles-and-objects) — Microsoft. Accessed 2026-11-25.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [[Access-Control-Matrix]] and [[Linux-Capabilities]].
