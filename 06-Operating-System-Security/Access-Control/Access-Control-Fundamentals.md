---
title: Access Control Fundamentals
aliases:
  - Access Control
  - Access Control Basics
tags:
  - operating-system-security
  - access-control
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control Fundamentals

> [!info]+ Key idea
>
> Access control is the set of rules and mechanisms that decide who or what may use a resource, and what they may do with it. Every modern operating system builds these decisions into the kernel so that programs cannot bypass them.

## Introduction and purpose

An operating system (the software that manages a computer's hardware and runs applications) holds many resources. These include files, directories, processes, network ports, devices, and memory. Different users and programs have different rights over these resources. Access control is the discipline of granting or denying those rights in a consistent way.

Without access control, any program could read any file, stop any process, or change any setting. That would make privacy, stability, and security impossible. Access control creates a boundary: a request crosses the boundary only if a rule allows it.

A useful way to think about access control is to ask four questions every time a request arrives. Who is asking? What are they asking for? What do they want to do? What does the policy say? These four questions map to identification, authentication, authorization, and the decision itself. The answers are recorded by accounting, which is logging and auditing.

> [!note]+ The AAA framework
>
> Security texts often describe three services: authentication (proving an identity), authorization (deciding what that identity may do), and accounting (recording what happened). Together these are called AAA. Access control spans all three, but the decision step is usually called authorization. See [[Identification-and-Authentication]], [[Authorization]], and [[Accounting-and-Auditing]].

## Depth level 1: fundamentals

### Core vocabulary

You must learn a small set of terms before anything else makes sense.

- A subject (the active entity that makes a request) is usually a user or a process. A process is a running program with its own identity.
- An object (the passive resource being requested) can be a file, directory, device, socket, or another process.
- An operation (the action being attempted) is something like read, write, execute, delete, or send signal.
- A policy (the rule that governs the decision) states which subjects may perform which operations on which objects.
- A reference monitor (the abstract machine that enforces the policy) checks every request and allows or denies it. See [[Reference-Monitor]].
- A credential (data that proves identity or authority) can be a password, a token, a key, or a group membership.

### The simplest model

Consider a file named `notes.txt` owned by a user named alice. A naive rule might say: alice may read and write the file, everyone else may only read it. When bob tries to write the file, the system checks the rule and denies the request. This is the entire idea in miniature. Everything else in this chapter adds detail, structure, and rigor to that check.

> [!info]+ Simple example
>
> Imagine a library. The books are objects. The readers are subjects. Borrowing is an operation. The librarian is the reference monitor. The library rules are the policy. The sign-out log is accounting. A reader cannot take a book without the librarian checking the rules. An operating system does the same thing millions of times per second, but in silicon and machine code.

### Why it matters in cybersecurity

Most security failures are access-control failures in disguise. A web application that lets one user read another user's data has a broken authorization check. A malware sample that gains administrator rights has defeated access control. A cloud storage bucket that is publicly readable had a misconfigured policy. Learning access control gives you the vocabulary to describe these problems precisely.

## Depth level 2: technical internals

### The decision pipeline inside a kernel

When a program performs a system call (a controlled entry into the kernel), the kernel does not simply trust the request. It builds a decision pipeline. The diagram below shows the general shape. Linux and Windows implement the same logical steps with different data structures.

```mermaid
flowchart TD
    A["User process makes a request"] --> B["Kernel traps into privileged mode"]
    B --> C["Build subject identity from credentials"]
    C --> D["Identify target object and requested operation"]
    D --> E["Retrieve policy rules for this object"]
    E --> F["Reference monitor evaluates rules"]
    F --> G{"Decision"}
    G -->|Allowed| H["Perform operation and return success"]
    G -->|Denied| I["Return access denied error"]
    H --> J["Record audit event if required"]
    I --> J
```

The important idea is that the decision happens inside the kernel, in privileged mode (a CPU state that allows access to all hardware and memory). User programs cannot reach around the check because every relevant operation goes through a system call that the kernel controls.

### Policy and mechanism separation

A good design separates policy from mechanism. Policy is the set of rules. Mechanism is the code that enforces them. Keeping them separate lets an administrator change rules without rewriting the kernel. For example, adding a user to a group changes policy, while the Linux permission check code stays the same.

This separation appears in both major operating systems. Linux stores policy in structures such as the user database and file mode bits. Windows stores policy in security descriptors and group policy. The enforcement code lives in the kernel in both cases. See [[Permissions-and-Policies]].

### Kernel data structures at a glance

On Linux, each process carries a credentials structure (often called `struct cred`) that holds its user ID, group IDs, and capabilities. Each file carries mode bits and an owner. The kernel compares the two during a permission check. See [[Process-Credentials-Linux]] and [[Linux-File-Permissions]].

On Windows, each process has an access token (a kernel object describing the security context). Each securable object has a security descriptor (a structure listing owners and access rules). The kernel compares the token against the descriptor. See [[Windows-Access-Tokens]] and [[Security-Descriptors]].

## Depth level 3: security analysis

### Threat model

Access control defends against several classes of threat.

- Unauthorized disclosure: a subject reads data it should not see.
- Unauthorized modification: a subject changes data it should not change.
- Privilege escalation: a subject gains rights beyond its assigned level. See [[Privilege-Escalation-AC]].
- Lateral movement: a subject uses one compromised account to reach other systems.
- Repudiation: a subject performs an action and later denies it, possible when accounting is weak.

### Root causes of access-control failures

Failures usually come from a small set of causes.

1. A missing check on a code path, so one route bypasses the policy.
2. A check in the wrong place, such as in a user program instead of the kernel.
3. An overly broad rule that grants more than needed.
4. A confused deputy, where a privileged program performs a dangerous action on behalf of an untrusted caller without checking the caller's rights.
5. A race condition (a timing flaw where state changes between check and use), often called time-of-check to time-of-use.

> [!warning]+ Check-and-use timing
>
> If code checks a file's permissions and then opens the file later, an attacker may swap the file between the two steps. Safe designs perform the check and the use as one atomic operation, or operate on an already-open file descriptor. This pattern is called complete mediation. See [[Complete-Mediation]].

### Detection and mitigation

Defenders detect access-control abuse through audit logs and monitoring. Linux offers the audit subsystem and `auditd`. Windows offers Security event logs and Sysmon. The key is to log denied attempts and changes to policy, such as adding a user to an privileged group. See [[Access-Control-Auditing]].

Mitigations include least privilege (give only the rights needed), default deny (block unless explicitly allowed), and separation of duties (split powerful actions across people). See [[Least-Privilege]], [[Default-Deny]], and [[Separation-of-Duties]].

## Depth level 4: practical implementation

All commands in this section are for authorized lab systems only. Use a virtual machine or container that you own.

### Inspecting identity on Linux

The following Bash commands show who you are and what groups you belong to.

```bash
# Print the current effective user name and numeric user ID
whoami

# Print real and effective user and group IDs
id

# List group memberships by name
groups
```

Explanation of each command:

- `whoami` prints the effective user name. It takes no options and reads the process credentials.
- `id` prints the user ID (`uid`), primary group ID (`gid`), and all supplementary groups. With no options it shows the current process. Add a user name as an argument to inspect another user, for example `id alice`.
- `groups` prints the names of all groups the current user belongs to. The first name is the primary group.

Expected output varies by machine. On a fresh lab user, `id` might print a line containing `uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo)`. Treat this as an illustration of the format, not a fixed result. Common errors include a command not found message if coreutils is missing, which is rare on standard distributions.

### Inspecting identity on Windows

The following PowerShell commands show the current Windows identity and its groups.

```powershell
# Show the current user and its security identifier
[System.Security.Principal.WindowsIdentity]::GetCurrent().Name
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value

# List all groups in the current access token
[System.Security.Principal.WindowsIdentity]::GetCurrent().Groups | ForEach-Object { $_.Value }
```

Explanation:

- `[System.Security.Principal.WindowsIdentity]::GetCurrent()` returns an object describing the current security context.
- `.Name` gives the human readable name in domain or machine form.
- `.User.Value` gives the security identifier (SID), a unique numeric identity.
- `.Groups` lists the SIDs of every group in the token. `ForEach-Object` prints each one. A SID is the Windows equivalent of a Linux UID or GID. See [[Windows-SIDs]] and [[Process-Credentials-Linux]].

These commands require only normal user rights. They change nothing. Expected output is a short list of names and SIDs; exact values depend on the machine.

### Testing a denied access

On a Linux lab, you can observe a denial without changing anything important.

```bash
# Attempt to read a file that only root can read
cat /etc/shadow 2>&1 | head -n 2
```

- `cat` reads a file.
- `/etc/shadow` stores password hashes and is readable only by root on typical systems.
- `2>&1` merges the error stream into the normal output so you can see it.
- `head -n 2` shows only the first two lines, which will be an error message on a normal user account.

A normal user should see a permission denied message. This is the reference monitor doing its job. Running the same command as root would reveal the file, which is why you should only do so in a disposable lab. See [[etc-shadow]].

## Depth level 5: advanced topics

### Hardware support for access control

Modern CPUs provide privilege levels that underpin software access control. On x86 these are called rings, with ring 0 for the kernel and ring 3 for user programs. On ARM they are called exception levels. A user program cannot read kernel memory or change control registers because the memory management unit (the hardware that maps virtual addresses to physical memory) enforces privilege bits on each page. See `04-Memory-Protection/` in this vault for the memory-side details.

Some systems add hardware roots of trust such as the Trusted Platform Module (a dedicated chip that stores keys and measurements). These can seal secrets to a measured boot state so that access to keys depends on the software that is running. See `02-Boot-Security/` in this vault.

### Mandatory versus discretionary control

Two broad families exist. In discretionary access control (DAC), the owner of a resource decides who may access it. In mandatory access control (MAC), a central policy decided by the administrator overrides the owner. See [[DAC]] and [[MAC]]. Linux supports both through file modes and through security modules such as SELinux and AppArmor. Windows combines owner-controlled descriptors with mandatory integrity levels. See [[Windows-Integrity-Levels]].

### Enterprise scale

At enterprise scale, access control is centralized. Directory services hold users and groups. Group policy pushes rules to many machines. Identity providers issue tokens that carry attributes. Auditing feeds a central log store. The same principles apply, but policy lives in a directory rather than a single file. See `11-Identity-and-Access-Management/` in this vault for the identity-side architecture.

### Performance considerations

Every access check costs time. Kernels cache results where safe. Linux uses access control caches in some paths, and Windows caches access checks in the object manager. Caching must be invalidated when policy changes, or stale decisions would grant old rights. This is one reason that changing a group membership may require a new login to take effect. See [[Windows-Access-Tokens]].

## Comparison of access-control approaches

Different systems place the decision in different hands. The table below summarises the main families so you can see where each design puts the authority. Each family is covered in its own note later in this chapter.

| Approach | Who decides | Typical example | Strength | Weakness |
|---|---|---|---|---|
| Discretionary (DAC) | The owner of the object | Unix file modes | Simple and familiar | Owner can grant too widely |
| Mandatory (MAC) | A central administrator policy | SELinux, integrity levels | Strong isolation | Harder to configure |
| Role based (RBAC) | A role assigned by an administrator | Corporate group roles | Easy to manage at scale | Roles can grow too powerful |
| Attribute based (ABAC) | A rule over many attributes | Cloud policies | Very flexible | Complex to reason about |
| Capability based | Possession of a token | Linux capabilities | Fine grained | Lost token means lost right |

> [!note]+ Layering is normal
>
> Real systems combine these families. A Windows machine uses discretionary descriptors for files and mandatory integrity levels to stop a low integrity process from writing to a high integrity object. A Linux machine uses owner-based file modes plus a mandatory security module. Layering is stronger than any single family because an attacker must defeat more than one barrier.

## Common mistakes and misconceptions

- Thinking that authentication is the same as authorization. Authentication proves who you are; authorization decides what you may do.
- Assuming a check in a user interface is enough. It can be bypassed; checks must be in the trusted component.
- Believing that encryption replaces access control. Encryption protects data at rest or in transit, but the running system still needs rules about who may decrypt.
- Forgetting that failed attempts must be logged as carefully as successful ones.

## Summary

Access control answers who, what, and under which rule, then records the result. The kernel is the trusted reference monitor. Linux compares process credentials to file metadata; Windows compares access tokens to security descriptors. Strong systems layer mandatory controls, least privilege, default deny, and careful auditing over that foundation.

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Access control](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [MITRE ATT&CK: Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-25.
- [RFC 4949: Internet Security Glossary](https://www.rfc-editor.org/rfc/rfc4949) — IETF. Accessed 2026-11-25.
