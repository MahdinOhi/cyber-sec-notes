---
title: Complete Mediation
aliases:
  - Complete Mediation
  - Check Every Access
tags:
  - operating-system-security
  - access-control
  - principles
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Complete Mediation

> [!info]+ Key idea
>
> Complete mediation means that every access to every protected object is checked, and that the check cannot be skipped. Caching is allowed only when the cached decision stays bound to the same object and the same rights. A single unchecked path defeats the whole policy.

## Introduction and purpose

A security check that runs most of the time is not a security control. It is a suggestion. Complete mediation is the requirement that every request reaches the check. It is one of the three properties of the reference monitor, alongside tamperproofness and simplicity. See [[Reference-Monitor]].

The requirement sounds obvious but is difficult in practice. Systems have many paths to an object: a normal system call, a special device interface, a memory mapped file, a handle inherited from a parent process. Each path must be covered. New features often add a path without adding a check, which creates a bypass.

> [!note]+ Mediation versus repetition
>
> Complete mediation does not mean repeating the full policy evaluation on every byte read. It means that every distinct access request is subject to an authorised decision. Binding the decision to a handle or descriptor keeps the check valid without repeating it. See the internals section below.

## Depth level 1: fundamentals

### The rule

State the rule plainly: no subject may reach an object without a decision by the trusted component. If you can find a route that avoids the decision, the system fails the rule. Security reviewers look for such routes deliberately.

### Check once, use many times

A file is opened once and read many times. The kernel checks permission at open time and returns a descriptor. Later reads use the descriptor, not the path name. The decision is made once but it governs every later use, so mediation remains complete. The descriptor is a capability that carries the granted rights. See [[Capability-Based-Access-Control]].

### Why path names are unsafe

A path name is a label, not an object identity. The same text can point to different objects at different times if a symbolic link changes. A check on the path followed by an operation on the path can examine one object and act on another. This is the time-of-check to time-of-use problem, and it is a direct violation of complete mediation.

## Depth level 2: technical internals

### Linux open and descriptor binding

When a process calls `open`, the kernel resolves the path to an inode, performs permission checks, and creates a file descriptor in the process table. The descriptor points to the inode, not to the path text. Later `read` calls receive the descriptor and the kernel validates it. Renaming the file does not change what the descriptor refers to. See [[Linux-File-Permissions]].

The `O_NOFOLLOW` flag and related options let a program refuse symbolic links during resolution. Some operations accept a directory file descriptor as a base so that resolution is anchored to a known object. These interfaces exist to make complete mediation possible in the presence of changing paths.

### Windows handles and access masks

Windows performs an access check when an object is opened and returns a handle with an access mask. Later operations specify the handle and an operation that must be within the mask. The object manager validates the handle each time. A process cannot construct a handle for an object it never opened because handles are indices into per-process tables. See [[Security-Descriptors]].

### The TOCTOU sequence

```mermaid
flowchart TD
    A["Program checks path permissions"] --> B["Attacker changes symbolic link"]
    B --> C["Program opens path again"]
    C --> D["Kernel opens different object"]
    D --> E["Unauthorised access despite successful check"]
```

The diagram shows why the check and the use must be one operation, or must both operate on an already bound descriptor. The safe version checks the object once and then uses the returned reference for all later work.

### Where hooks are needed

On Linux, the security hooks must cover file operations, process operations, socket operations, and system calls that change credentials. On Windows, the security reference monitor must be consulted by the object manager for every object type. A new kernel interface that creates objects or exposes data must go through the same path. See [[Reference-Monitor]].

## Depth level 3: security analysis

### Bypass through new interfaces

History provides many examples of new kernel features that initially lacked security checks. When such a feature exposes data or devices, an attacker can reach it without a decision. The defensive process is to require a security review for every new entry point and to test that mandatory modules see the operation.

### Caching hazards

Caches are necessary for performance but dangerous for correctness. A cached allow decision becomes wrong when policy changes. Windows tokens are snapshots, so a group change does not affect an existing token. Linux security modules cache label decisions and invalidate them when labels change. If invalidation is missed, stale access persists. See [[Windows-Access-Tokens]].

### Race conditions

A time-of-check to time-of-use race is a specific mediation failure. The attacker changes the state between two steps. Defensive coding uses atomic operations, file descriptors, or locks so that the object cannot change. Privileged programs are held to a higher standard because the impact is larger. See [[Privilege-Escalation-AC]].

### Detection

Testing for complete mediation means trying alternate paths. For a file, try the normal path, a symbolic link path, a memory mapped view, and a backup copy. Each should produce the same decision. Kernel audit tooling can show which system calls were used. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. These examples demonstrate descriptor binding without changing important files.

### Observing descriptor binding

```bash
# Open a file and keep its descriptor in the shell
exec 9>/tmp/bound-file.txt

# Confirm the descriptor and its target
ls -l /proc/$$/fd/9

# Rename the path, then write through the descriptor
mv /tmp/bound-file.txt /tmp/renamed-file.txt
echo "still the same object" >&9

# Close the descriptor
exec 9>&-
```

- `exec 9>file` opens file for writing and binds it to descriptor 9 in the shell.
- `ls -l /proc/$$/fd/9` shows the link target. `$$` is the shell process ID.
- `mv` renames the path. The descriptor still points to the same file.
- `echo ... >&9` writes through the descriptor.
- `exec 9>&-` closes it.

Expected result: the write succeeds and the data appears in the renamed file. This shows that the decision made at open time remains bound to the object. A common error is assuming the old path still works; it does not, because the name changed. See [[Process-Credentials-Linux]].

### Windows handle view

```powershell
# Open a file with a .NET stream and show its identity
$stream = [System.IO.File]::Open(
    'C:\Lab\bound-file.txt',
    [System.IO.FileMode]::Open,
    [System.IO.FileAccess]::Read)
$stream.Name
$stream.Close()
```

- `[System.IO.File]::Open` opens a file with a mode and access level. The arguments name the path, the file mode, and the requested access.
- `.Name` prints the path used, which is for display only.
- `.Close()` releases the handle.

This is a read-only demonstration of handle lifecycle. Expected output is the file path. Always close handles so that authority is released. See [[Capability-Based-Access-Control]].

## Depth level 5: advanced topics

### Atomic check and use interfaces

Operating systems add interfaces that combine a check and an action. Linux provides operations that accept a directory descriptor and a file name so that resolution starts from a known object. Some systems provide an open operation that refuses to follow symbolic links. These interfaces let applications achieve complete mediation even when the file system is changing.

### Kernel design discipline

A secure kernel design requires that all security relevant operations pass through common helpers. When a subsystem needs a new operation, it calls the same permission function rather than implementing its own. Code review focuses on paths that bypass these helpers. This discipline is more important than any single check because it scales to new features.

### Formal verification

High assurance projects attempt to prove that every path to an object includes a check. This requires a complete model of the kernel and its interfaces. It is expensive and usually limited to a small kernel. The result is strong evidence that complete mediation holds. See [[Reference-Monitor]].

### Relationship to other principles

Complete mediation is the enforcement companion of default deny. A default deny rule only helps if every request reaches the rule. Least privilege limits what a granted subject can do, and separation of duties limits what one subject can do alone. All four principles are needed together. See [[Default-Deny]].

## Worked example: a privileged helper

A set-user-ID helper renames a file supplied by a user. A naive implementation checks the path, then renames it by path. An attacker replaces the path with a symbolic link between the two steps, causing the helper to rename a protected file. A correct implementation opens the parent directory once, validates the object through the directory descriptor, and performs the rename relative to that descriptor. The check and the use now refer to the same object. This is complete mediation applied to a real class of vulnerability. See [[SUID]].

## Comparison of safe and unsafe patterns

| Pattern | Mediation | Risk |
|---|---|---|
| Check path then open path | Broken | Symbolic link race |
| Check path then open descriptor | Partial | Object may still change before open |
| Open descriptor then check descriptor | Strong | Check follows the bound object |
| Check once and use handle with access mask | Strong | Relies on handle integrity |

## Designing for complete coverage

Complete mediation is a property of the whole system, not of one check. Achieving it requires discipline at every layer.

Start by enumerating every route to each protected object. Include normal system calls, memory mapped access, device interfaces, inheritance of handles, and administrative tools. A route that is easy to forget is the one used by a background service or a recovery tool. Record the routes in a table and mark which one performs the decision. Any route without a decision is a gap.

Next, centralise the decision in a shared helper. When several subsystems call the same permission routine, a fix applies everywhere. Duplicate implementations drift apart. Code review should reject a new permission check written from scratch when an existing helper could be used.

Then test the negative case on every route. A test that only proves allowed access works says nothing about coverage. For each route, attempt the operation from a subject that should be denied and confirm the denial. Automated tests that assert denial catch accidental openings introduced by later changes.

Finally, review new interfaces. When a kernel feature, a new file system, or a new API is added, ask whether it reaches protected objects and whether the existing check applies. This question belongs in the design review, not after release.

## Case studies in mediation failure

Research and incident reports show recurring patterns. A new system call exposed a kernel object without calling the standard permission helper, allowing user code to bypass a discretionary check. A privileged helper checked a path and then opened it by name, allowing a symbolic link swap. A caching layer kept an allow decision after the object's policy was tightened, so old access persisted. Each case is a different failure of the same requirement.

The fixes follow the causes. Route the new interface through the common helper. Bind the check to an opened descriptor or handle. Invalidate caches when policy changes. Notice that none of these fixes adds a new feature; each removes a shortcut. This is why complete mediation is often achieved by deleting exceptional paths rather than adding code. See [[Reference-Monitor]].

## Mediation beyond files

The principle applies to more than file access. Process operations such as sending a signal require a check that the caller has authority over the target. Loading a kernel module requires a check that the caller holds the appropriate capability or privilege. Opening a network socket requires a check on the process attributes and the mandatory policy. Creating a child process may require a check on the transition to a new security context. Each of these is an object or operation that a subject can reach, and each needs a decision point.

Administrative interfaces are a frequent blind spot. A management tool that can change policy often runs as a privileged service and accepts requests from less privileged clients. If the service applies its own authority to the request without checking the client, the tool becomes a bypass of every other rule. The fix is the same as for any privileged helper: validate the caller and act with the caller's authority or an explicitly granted narrow one. See [[Privilege-Escalation-AC]].

## Common mistakes and misconceptions

- Repeating a path based check and assuming that makes it safer.
- Caching an allow decision indefinitely after policy changes.
- Assuming a check in a user interface cannot be bypassed.
- Forgetting new kernel interfaces when reviewing coverage.

## Summary

Complete mediation requires that every access reach the check and that the check stay bound to the same object. File descriptors and Windows handles achieve this by carrying the decision forward. Path based checks can be defeated by races. Enforce the principle through common kernel helpers, careful interface design, and testing of alternate paths. Remember that the requirement covers signals, sockets, module loading, and administrative tools as well as files. Any privileged helper that acts on a caller's request without checking that caller is a bypass, so validate the caller before acting. New interfaces should be reviewed for coverage at design time, because adding a shortcut is far easier than removing one later.


## Scenario review

A check that can be skipped is not a control, so coverage matters more than the check itself.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A helper checks a path then opens it; describe the race and the safe alternative.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A new kernel interface exposes a device; list the review questions it must answer.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An allow decision is cached after policy is tightened; explain the result.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Saltzer, J. H. and Schroeder, M. D. — The Protection of Information in Computer Systems (1975)](https://doi.org/10.1109/PROC.1975.9939) — IEEE. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Handles and objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/handles-and-objects) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Reference-Monitor]] and [[Default-Deny]].
