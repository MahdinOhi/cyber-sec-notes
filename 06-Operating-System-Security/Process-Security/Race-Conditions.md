---
title: Race Conditions in Process Security
aliases:
  - Race Conditions
tags:
  - operating-system-security
  - process-security
  - vulnerabilities
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Race Conditions in Process Security

> [!info]+ Key idea
>
> A race condition happens when the result of an operation depends on the timing of events that the program does not control. In process security the classic form is a check followed by a use, where an attacker changes the object between the two steps.

## Introduction

Processes run concurrently. The scheduler may switch between them at any moment, as described in [[Context-Switching]]. This concurrency is usually invisible to programmers, but it creates a class of bugs called race conditions. A race condition occurs when two or more execution flows access shared state and the outcome depends on the order in which they run.

The security-relevant form is the time-of-check to time-of-use problem, abbreviated TOCTOU. A program checks a property of an object, then uses the object. If an attacker can change the object between the check and the use, the program acts on something different from what it checked.

This note explains how races arise, the TOCTOU pattern, examples relevant to processes and files, detection and mitigation, and how to reason about them. It does not provide working exploit code. All exercises use an isolated lab.

## Why Concurrency Creates Races

A statement in a high-level language often becomes several machine instructions. A check such as "is this file owned by the user?" involves a system call, a comparison, and a branch. A later open involves another system call. Between those calls, the scheduler can run a different process.

If the second process changes the file, the first process's decision becomes stale. The program trusts a fact that was true a moment ago but is no longer true. This is the essence of a race.

Threads inside one process have the same problem with ordinary variables. Two threads that increment a counter may both read the same value and both write the same result, losing one increment. This is a data race. It is a correctness bug and can become a security bug when the counter controls access or resource allocation.

> [!note]+
>
> A race does not require an attacker to run at the same instant in a precise way. It requires only that the attacker can win the timing contest often enough. Repeating the attempt usually succeeds eventually.

## The TOCTOU Pattern

The pattern has two steps.

Step one is the check. The program calls a function that reports a property, such as `stat` on a path, and decides whether to proceed.

Step two is the use. The program calls a second function that acts on the path, such as `open`.

The gap between them is the race window. An attacker who can modify the path during that window can make the check apply to one object and the use apply to another. A symbolic link is the classic tool for this: the check follows the link to a safe file, then the link is changed to point at a sensitive file before the open.

```mermaid
flowchart TD
    A["Program checks path"] --> B["Check returns safe result"]
    B --> C["Race window"]
    C --> D["Program opens path"]
    D --> E["Object changed during window"]
    E --> F["Program acts on different object"]
    C --> G["Attacker modifies path"]
    G --> E
```

The diagram shows the race window between check and use. Mitigation removes the window by combining the two steps into one atomic operation (an operation that completes without interruption from another process).

## Process-Related Examples

Set-user-identification programs. A privileged program that checks a path and then opens it can be tricked if the path is in a writable directory. The check sees a safe file; the open reaches a sensitive file. This is why privileged code should avoid user-writable paths entirely.

Temporary files. A program that creates a predictable temporary file name and then writes to it may be raced by an attacker who creates a symbolic link with that name first. Safe libraries create temporary files atomically with random names and restrictive permissions.

Signal handling. A program that checks a flag and then acts on it can be interrupted by a signal that changes the flag. The handler runs asynchronously, as described in [[Signals-OS]]. Use signal masks to protect critical sections.

Shared memory. A privileged process that reads a value from memory shared with an unprivileged process must revalidate it every time. The value can change after validation. See [[IPC-OS]].

File replacement during update. An installer that checks a file hash and then executes the file can be raced if an attacker can replace it between the checks. Verify after opening the handle, not before.

## Detection

Race conditions are difficult to detect after the fact because the event sequence looks like normal operations. Detection focuses on the prerequisites.

Watch for processes creating symbolic links in directories writable by others, especially when a privileged process is about to access a predictable path.

Watch for rapid creation and deletion of files with predictable names. This is often an attacker preparing a race.

Watch for privileged processes accessing paths under user-controlled directories. A root process opening a file in a user's home directory is common, but the combination with a symbolic link is suspicious.

On Linux, audit rules can watch `symlink`, `rename`, and `openat` system calls in sensitive directories. Correlating them by process identifier and timestamp reveals preparation.

On Windows, Sysmon event identifier 11 records file creation and event identifier 12 records file creation streamed. Event 26 records a file executed by a image load. Monitoring temporary directories for rapid create and rename patterns can reveal race attempts.

> [!note]+
>
> Focus on behaviour that enables a race rather than on the race itself. The actual moment of the race produces no distinctive single event.

## Mitigation

Mitigation removes the gap or removes the attacker's ability to change the object.

Use atomic operations. Open the file first, then check properties through the handle you already own. On Linux, `openat` with `O_NOFOLLOW` and `O_CLOEXEC` avoids symbolic-link following in the final component. On Windows, open with explicit flags and check the handle.

Use private directories. Create temporary files in a directory that only your process can write. Random, unpredictable names reduce the chance of an attacker guessing the target.

Hold a lock. Where several processes cooperate, use file locks or kernel primitives to make the check and use one critical section.

Revalidate after use. If the object can change, read the value again after acting and confirm consistency. This is weaker than atomicity but useful.

Drop privilege. A process that does not hold elevated identity cannot be tricked into using that identity. Privilege dropping before file operations removes many TOCTOU opportunities. See [[Process-Credentials-Process]].

Avoid shared writable memory for trusted decisions. A privileged process should copy values into private memory before validating them. See [[IPC-OS]].

## Safe Lab Exercise

In an isolated Linux virtual machine, write a harmless program that creates a temporary file using `mkstemp`, which creates a unique file with restrictive permissions in one atomic step. Compare with a second program that uses a predictable name and `fopen`. Use `strace` to observe the different system call sequences. Do not build an exploit; the goal is to see how atomic creation removes the window. Clean up all files.

## Common Mistakes and Misconceptions

A race condition is not the same as a deadlock. A deadlock is a state where two processes wait for each other forever. A race is about timing and order of access.

A race is not always an attack. Many races are ordinary bugs that corrupt data. They become security issues when the shared state affects an access decision.

Adding a sleep does not fix a race. It only changes the timing. Correctness requires atomicity or synchronisation.

## Advanced Perspective

Kernel code faces the same problem. A system call that looks up a path and then uses it must hold appropriate locks or use reference-counted objects so the target cannot disappear. Historic kernel vulnerabilities have come from exactly this pattern, which is why kernel developers use helpers that combine lookup and reference acquisition.

Hardware adds another layer. Memory operations on different cores may become visible in different orders because of caching and reordering. Synchronisation primitives such as fences and atomic instructions exist to make the order predictable. High-level languages provide memory models that describe these guarantees.

Research in this area includes static analysis tools that find check-then-use patterns automatically, and runtime tools that deliberately inject delays to expose races during testing. Both are used in security-critical development.

## Historical Background

Race conditions were recognised as soon as systems began running multiple processes. Early time-sharing systems exposed them through shared files and global variables. Developers initially treated them as rare programming mistakes, but high-profile incidents showed that an attacker could deliberately create the timing needed to exploit them.

The concept was formalised in security literature through the time-of-check to time-of-use pattern. Textbooks and standards began to warn against validating a path and then opening it. Libraries responded with atomic helpers: `mkstemp` for temporary files and open-with-flags for safe file access.

Kernel developers faced the same problem internally. A system call that looks up an object and then uses it must hold a reference so the object cannot vanish. Many historic kernel vulnerabilities came from missing references. Modern kernel code uses helpers that combine lookup and reference acquisition into one operation.

## Comparison with Other Bug Classes

A race condition differs from a memory-corruption bug. Memory corruption writes outside an intended region; a race uses correct operations in the wrong order. The fix is different too: synchronisation and atomicity rather than bounds checks.

A race also differs from a logic flaw. A logic flaw produces wrong behaviour for every input; a race produces wrong behaviour only for some timings. This makes races hard to reproduce and easy to dismiss during testing.

Deadlocks are related but opposite. A deadlock is a permanent wait; a race is an unwanted ordering. Locking can fix a race and cause a deadlock if applied carelessly, which is why lock ordering matters.

## Additional Lab Exercise

In an isolated Linux virtual machine, write two small programs. The first creates a temporary file with `mkstemp` and writes to it through the returned descriptor. The second uses a predictable name with `fopen`. Use `strace` to compare the system calls. Observe that the atomic version combines creation and permission setting in one call, removing the window. Do not attempt to exploit the unsafe version. Clean up all files.

## Key Takeaways

The check and the use must be one operation, or the attacker must be unable to change the object between them.

Atomics, private directories, and locks remove the window. Revalidation reduces risk but is weaker.

Privilege dropping removes the value of winning the race, because the process no longer has power to misuse.

## Race Conditions in Threads

Threads in one process share memory, so they are a common source of races. A data race occurs when two threads access the same variable and at least one writes, with no synchronisation between them. The result is undefined in many languages and unpredictable in practice.

A security example is a cached privilege flag. A main thread checks whether a user is authorised and sets a flag; another thread can change the user context between the check and the use. Without a lock or an atomic variable, the program may use a stale authorisation decision.

The fix is to use synchronisation primitives. Mutexes (mutual exclusion locks that allow one thread at a time) protect critical sections. Atomic operations perform read-modify-write as one indivisible step. Read-write locks allow many readers but one writer. Each has costs and deadlock risks, so the smallest correct critical section is best.

Signal handlers add another dimension because they interrupt normal control flow. A handler that modifies a variable read by the main loop creates a race. The usual pattern is to declare the variable as a signal-safe atomic type and keep the handler minimal. See [[Signals-OS]].

## Comparison with Windows Practices

Windows programmes face the same TOCTOU pattern but use different helpers. Opening a file with a desired access mask and then querying the handle avoids a separate path check. Functions that accept a handle rather than a path are safer because the handle names the exact object that was opened.

Windows also provides transactional operations for file and registry changes, which can make a group of changes atomic. Attackers have used transactions to hide image changes, a variant related to hollowing, but the underlying idea of atomicity is sound when used by legitimate code.

In both systems the principle is the same: hold a reference to the object, not a string that names it. A path is a description that can change; a handle is a stable reference to a specific object.

## Troubleshooting Race Symptoms

Races are notorious for being hard to reproduce. A bug that appears once in a thousand runs may never appear in a developer's test. Increase the chance of reproduction by running the program with many threads and by adding artificial delays around suspicious operations. Tools that inject scheduling delays exist for this purpose.

When a failure appears only under load, suspect a race. When it appears only on a particular machine, suspect configuration or hardware differences that change timing. Record thread identifiers and timestamps in logs so the order can be reconstructed.

## Defensive Checklist

- Prefer functions that accept a handle over functions that accept a path.
- Use `O_NOFOLLOW` and related flags when the final path component is untrusted.
- Create temporary files with atomic, random-name helpers.
- Keep privileged code out of user-writable directories.
- Protect shared variables with locks or atomic operations.
- Keep signal handlers minimal and use signal-safe variables.
- Copy shared-memory values into private memory before validating them.
- Add timing stress to tests of security-critical code.

## Final Note on Scope

All programs suggested here are harmless demonstrations of safe API use. Do not attempt to exploit a race on a shared system. The educational goal is to recognise the check-then-use pattern and to choose atomic operations in your own code.

## Summary

A race condition makes the result depend on event timing. The security-relevant form is time-of-check to time-of-use, where an attacker changes an object between validation and use. Relevant examples include set-user-identification programs, temporary files, signal handlers, and shared memory. Detect the prerequisites through file and link telemetry; mitigate with atomic operations, private directories, locks, revalidation, privilege dropping, and private copies of shared values. Study atomic creation with `mkstemp` in a lab, not exploit construction.

## References

- [TOCTOU race condition — MITRE CWE-367](https://cwe.mitre.org/data/definitions/367.html) — MITRE. Accessed 2026-11-25.
- [open(2) — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [mkstemp(3) — Linux manual page](https://man7.org/linux/man-pages/man3/mkstemp.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [CreateFileA function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea) — Microsoft. Accessed 2026-11-25.
- [IPC-OS note in this vault] — Operating System Security textbook. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-10 Information Input Validation](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
