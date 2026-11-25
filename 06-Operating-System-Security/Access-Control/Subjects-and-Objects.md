---
title: Subjects and Objects
aliases:
  - Subjects and Objects
  - Access Control Entities
tags:
  - operating-system-security
  - access-control
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Subjects and Objects

> [!info]+ Key idea
>
> A subject is the active party that requests access, and an object is the passive resource being requested. Every access-control decision is a statement about which subject may perform which operation on which object.

## Introduction and purpose

Access control is a relationship, and every relationship has two ends. At one end is something that acts. At the other end is something that is acted upon. Security texts call these the subject and the object. Learning to identify them precisely is the first step in analysing any permission problem.

The words are deliberately abstract. A subject is not always a human. An object is not always a file. A subject can be a background service, a container, a virtual machine, or a thread inside a process. An object can be a file, a directory, a device, a network socket, a shared memory region, a registry key, or a process. The abstraction lets one set of rules cover many different resources.

> [!note]+ Active and passive
>
> The subject is active: it initiates a request. The object is passive: it waits to be accessed. A single entity can be a subject in one moment and an object in another. A process that reads a file is a subject; the same process becomes an object when another process sends it a signal.

## Depth level 1: fundamentals

### Defining a subject

A subject is an entity that can cause an operation to happen. Common subjects include:

- a human user, represented in the system by an account;
- a process running on behalf of that user;
- a thread, which is a unit of execution inside a process;
- a service or daemon, which is a program that runs in the background;
- a container or virtual machine, when the host treats it as a security boundary.

The operating system does not usually make decisions about a human directly. It makes decisions about a process and the credentials that process carries. The human is several steps away. This distinction explains why an attacker who controls a process inherits that process's rights. See [[Process-Credentials-Linux]].

### Defining an object

An object is any resource that can be accessed. Common objects include:

- files and directories;
- devices such as disks and serial ports;
- sockets, which are network communication endpoints;
- processes and threads;
- memory segments and shared memory;
- on Windows, registry keys and kernel objects such as events and semaphores.

Each object has some metadata that describes who owns it and what rules apply. The form of that metadata differs between systems. See [[Security-Descriptors]] for the Windows view.

### Operations connect them

An operation is the verb that links subject to object. Read, write, execute, delete, change permissions, and send signal are typical operations. A subject alone is harmless and an object alone is harmless; the operation is what the policy evaluates.

## Depth level 2: technical internals

### How Linux represents subjects

On Linux, a process is a subject. The kernel attaches a credentials structure to every process. That structure contains the real user ID, effective user ID, saved set-user ID, real and effective group IDs, supplementary groups, and a set of capabilities (fine-grained privileges). When the process opens a file, the kernel reads this structure. See [[Linux-UID-and-GID]] and [[Linux-Capabilities]].

A thread is also a subject at the kernel level. Linux implements threads as tasks that share many resources but carry their own credential pointers. The kernel may allow credentials to differ per thread, though most programs keep them identical.

A file descriptor is an interesting special case. Once a process has opened a file, later operations use the descriptor rather than the path name. The kernel checks permission at open time and then trusts the descriptor for later reads and writes. This design avoids repeated checks and also closes a timing hole. See [[Complete-Mediation]].

### How Linux represents objects

Files are objects with an owner user ID, an owner group ID, and mode bits. The mode bits describe read, write, and execute rights for owner, group, and others. Some file systems also support access control lists, which are extra rules attached to the object. See [[Linux-File-Permissions]] and [[POSIX-ACLs]].

Kernel objects such as pipes, sockets, and shared memory appear in the file system as special entries, and the same metadata applies. Processes are objects too: sending a signal to a process requires that the subject's credentials match the target's credentials, subject to capability checks.

### How Windows represents subjects

Windows uses an access token as the subject's identity. A token is a kernel object that holds a security identifier (SID) for the user, SIDs for all groups, and a list of privileges (special rights such as shutting down the system). The token also records an integrity level, which is a mandatory trust rating. See [[Windows-Access-Tokens]], [[Windows-Privileges]], and [[Windows-Integrity-Levels]].

Every process has a primary token. Individual threads may have an impersonation token, which lets a server temporarily act as a client. Impersonation is a deliberate and dangerous feature: a confused deputy bug can arise if a server acts with the client's token without proper checks.

### How Windows represents objects

Windows calls an object securable if it has a security descriptor. A security descriptor contains the owner SID, the group SID, a discretionary access control list (DACL) that grants or denies rights, and a system access control list (SACL) that controls auditing. See [[Security-Descriptors]], [[DACL-and-ACE]], and [[SACL-and-Auditing]].

The diagram below shows how subject and object meet inside the Windows kernel.

```mermaid
flowchart TD
    A["Process with access token"] --> B["Token holds user SID and group SIDs"]
    B --> C["Thread requests handle to object"]
    C --> D["Object manager locates security descriptor"]
    D --> E["DACL entries compared with token SIDs"]
    E --> F{"Any denied or allowing entry matches"}
    F -->|Allowed| G["Grant requested access rights"]
    F -->|Denied| H["Return access denied status"]
    G --> I["Object manager returns handle"]
```

The token is the subject side, the security descriptor is the object side, and the DACL comparison is the decision. The result is a handle, which is a reference to the object that carries the granted rights.

## Depth level 3: security analysis

### Confused deputy

A confused deputy occurs when a privileged subject performs an action for an untrusted subject without checking the untrusted subject's rights. The privileged program is the deputy. The classic fix is for the deputy to verify that the original caller is allowed, or to drop its own privileges before acting.

Real examples include set-user-ID programs on Linux that read files named by a user without validating the path. See [[SUID]] and [[Privilege-Escalation-AC]].

### Subject substitution and impersonation

If a system identifies the subject incorrectly, an attacker can slip through. Impersonation is a legitimate Windows feature, but a server that impersonates a client and then accesses a resource with the wrong token can be tricked. Linux has a related concern with set-user-ID and file-system user IDs. The defensive rule is to know exactly which identity is active at every moment.

### Object aliasing and the TOCTOU problem

A path name is not a stable object identity. The same string can point to different objects at different times if an attacker changes a symbolic link. A check that uses a path name and a later operation that uses the same path name can therefore examine one object and act on another. This is the time-of-check to time-of-use problem. Safe code operates on a file descriptor or handle obtained once, so that subject and object stay bound together. See [[Complete-Mediation]].

### Detection

Audit rules should record when a subject of one identity attempts to use an object owned by another identity, especially when the operation is privileged. On Linux, `auditd` can watch a file and record the user ID of the process that touches it. On Windows, object access auditing uses SACL entries. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

All commands below run in an authorized lab, such as a disposable Linux virtual machine.

### Viewing the subject on Linux

```bash
# Show the effective identity and all groups of the current shell
id

# Show the identity of every process in a readable table
ps -eo user,uid,pid,comm | head -n 10
```

- `id` reads the current process credentials. With no argument it describes your shell.
- `ps -eo user,uid,pid,comm` lists every process with four columns: the user name, numeric user ID, process ID, and command name. The `-e` flag selects every process, and `-o` chooses the output columns.
- `head -n 10` limits the display to ten lines.

Expected output is a table of processes and their owners. You will usually see many processes owned by root and a few owned by your lab user. This is normal. No special rights are required.

### Viewing the object on Linux

```bash
# Show owner, group, mode bits, and name for files in the current directory
ls -l

# Show the numeric owner and group IDs instead of names
ls -ln
```

- `ls -l` uses a long listing format. The first column shows the file type and mode bits, the third shows the owner name, and the fourth shows the group name.
- `ls -ln` replaces names with numeric IDs. The `n` flag stands for numeric. This is useful when a name cannot be resolved.

A typical line begins with something like `-rw-r--r--` followed by a link count, owner, group, size, date, and name. The exact values are machine specific and should be treated as illustrative.

### Viewing subject and object on Windows

```powershell
# Show the subject identity
whoami /user

# Show the owner of a file (object metadata)
Get-Acl -Path C:\Windows\System32\notepad.exe | Select-Object -ExpandProperty Owner
```

- `whoami /user` prints the current user name and SID. The `/user` switch requests only the user information.
- `Get-Acl` retrieves the security descriptor of a file or registry key. `-Path` names the object. The pipeline sends the result to `Select-Object`.
- `Select-Object -ExpandProperty Owner` prints just the owner field instead of the whole object.

These commands are read-only and need no elevation. `Get-Acl` may print an owner in the form `NT AUTHORITY\SYSTEM`, which is a built-in account name. If access to a protected object is denied, run the command in an elevated shell only inside your lab. See [[Windows-SIDs]].

## Depth level 5: advanced topics

### Subjects in virtualized and container environments

Containers complicate the subject model. Inside a container, root appears to be a powerful subject, but the host kernel maps that identity to an unprivileged host user through user namespaces. The container process is still a Linux process on the host, so the host always sees the true subject. This mismatch is a common source of escape vulnerabilities. See `03-Linux-Security/` and `05-Process-Security/` in this vault.

Virtual machines add another layer. The hypervisor treats each virtual machine as a subject when it requests access to host resources such as devices or shared memory. Hardware virtualization extensions help enforce this boundary.

### Object managers and namespaces

Windows centralizes object handling in the object manager, a kernel component that gives every named object a consistent namespace and a single place to apply security. Linux uses several namespaces: file system paths, process IDs, user IDs, mount points, and network resources. Namespaces make objects appear different to different subjects, which is the basis of container isolation.

### Audit identity versus real identity

Advanced analysis distinguishes the real identity, the effective identity, and the identity recorded in logs. A process may start as one user and change to another through a set-user-ID executable. Audit systems must record the original login user and the current effective user to reconstruct who did what. Linux audit uses terms such as `auid` for the audit user and `uid` for the current user. Windows records both the user SID and the impersonation SID in some events. See [[Accounting-and-Auditing]].

### Limitations of the model

The subject-object model is simple, but real systems have nuances. A process can be both subject and object. Groups can be nested. Rights can be inherited from a parent object. A single request may require several operations, each evaluated separately. Keep the model in mind as a thinking tool, not a literal description of every line of kernel code.

## Linux and Windows side by side

The same abstract idea appears in both major operating systems under different names. The table below maps the vocabulary so you can translate between them.

| Concept | Linux | Windows |
|---|---|---|
| Active subject | Process with credentials | Process or thread with an access token |
| Subject identity | Real and effective UID and GIDs | User SID and group SIDs |
| Extra privileges | Capabilities | Privileges in the token |
| Passive object | File, socket, process, device | Securable object with a security descriptor |
| Object owner metadata | Owner UID and GID | Owner SID |
| Access rules | Mode bits and POSIX ACLs | DACL entries |
| Audit rules | Audit subsystem rules | SACL entries |

Understanding this mapping prevents a common error: reading a Windows description and assuming Linux works the same way, or the reverse. The principles match, but the structures differ. For example, a Windows token is a single object that travels with the process, while Linux spreads identity across several fields in the credentials structure. See [[Windows-Access-Tokens]] and [[Process-Credentials-Linux]].

## Common mistakes and misconceptions

- Assuming the human is the subject. The kernel sees a process and its credentials.
- Treating a path name as a permanent object identity. It is only a label that can change.
- Forgetting that services are subjects too, and often run with high privilege.
- Believing that a read-only object is safe when a subject can change its permissions first.

## Summary

Subjects act and objects are acted upon. Linux represents subjects with process credentials and objects with file metadata and kernel structures. Windows represents subjects with access tokens and objects with security descriptors. The decision compares the two, and the result is a grant or denial. Understanding this pair makes every later topic clearer.

When you examine a security incident, start by naming the subject and the object. Ask which identity was active, which resource was touched, and which operation was performed. That habit turns a confusing event into a precise statement that you can check against a policy. It also reveals where a check was missing: most breaches are a subject reaching an object that the policy should have blocked.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Securable objects](https://learn.microsoft.com/en-us/windows/win32/secauthz/securable-objects) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Access tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Access-Control-Fundamentals]]
