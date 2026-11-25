---
title: Process Credentials in Linux
aliases:
  - Process Credentials Process
  - Linux Process Credentials
tags:
  - operating-system-security
  - process-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Credentials in Linux

> [!info]+ Key idea
>
> Process credentials are the kernel's record of who a process is and what it may do. They include user and group identifiers, supplementary groups, capabilities, and security context, and they are the inputs to nearly every access check.

## Introduction

When a process asks the kernel to open a file, send a signal, or bind a privileged port, the kernel does not look at the program name. It looks at the process credentials. Credentials are the set of security attributes attached to a task in kernel memory. They answer the question "who is asking?" for every access decision.

Understanding credentials is central to process security. An attacker who gains code execution in a process inherits that process's credentials. If the process runs as root, the attacker effectively becomes root. If it runs as an unprivileged user, the attacker is limited by that user's permissions. Much of defensive design is about reducing credentials at the right moment.

This note explains the Linux credential model: real, effective, and saved user identifiers; group identifiers; capabilities; filesystem identifiers; and the security context used by mandatory access control. It covers how credentials change across fork, exec, and privilege-dropping operations, and how to inspect them. Windows uses access tokens instead, covered in [[Windows-Access-Tokens-Process]].

## The Credential Structure

Linux stores credentials in a kernel structure often called `struct cred`. A task holds a pointer to this structure. Several tasks may share the same credential structure until one changes it; the kernel then makes a private copy. This copy-on-write approach is similar to the memory technique described in [[Fork-and-Exec-OS]].

The structure contains these fields:

- Real user identifier (UID). This identifies the owner of the process. It is set at login and rarely changes.
- Effective user identifier (EUID). This is the identity used for most permission checks. It is the field that matters when opening files.
- Saved set-user identifier (SUID). This stores a copy of the effective identifier so a privileged program can temporarily drop and later regain privilege.
- Real group identifier (GID), effective group identifier (EGID), and saved set-group identifier (SGID). These play the same roles for groups.
- Supplementary group list. A user may belong to several groups; all of them are considered during access checks.
- Capability sets. These split the all-powerful root identity into named privileges. See below.
- Filesystem user and group identifiers. These are used for certain filesystem checks, mainly related to set-user-identification directories and mandatory locking.
- Security context. A label used by a Linux security module such as SELinux or AppArmor.

Because the structure lives in kernel memory, user code cannot edit it directly. It can only request changes through system calls such as `setuid`, `setgid`, `seteuid`, and `capset`, or through exec of a set-user-identification file. The kernel applies rules to each request.

> [!note]+
>
> The credentials of a process are not the same as the credentials of a user account. A user may log in once and have many processes, each with a slightly different credential state.

## Real, Effective, and Saved Identifiers

The three user identifiers confuse many learners, so an example helps. Suppose a user with identifier 1000 runs a set-user-identification program owned by root, identifier 0.

- Before exec, the process has real UID 1000 and effective UID 1000.
- When exec loads the set-user-identification file, the kernel sets the effective UID to 0 and the saved set-user identifier to 0. The real UID stays 1000.
- Most access checks use the effective UID, so the program can read root-owned files.
- The program can temporarily set its effective UID to 1000 to perform work as the user, then set it back to 0 because the saved identifier is 0.
- After the program finishes privileged work, it should permanently drop privilege by setting all three identifiers to 1000. Once that happens, it cannot regain root.

This design lets a program follow the principle of least privilege (use only the permissions needed for the current task) without restarting. It is the mechanism behind traditional set-user-identification utilities.

The rules for changing identifiers depend on whether the process is privileged. A process with effective UID 0 may set any identifier. An unprivileged process may set its effective UID only to its real UID, its saved set-user identifier, or its own identifier. These rules prevent an ordinary user from granting themselves privilege.

```c
#include <unistd.h>
#include <stdio.h>

int main(void) {
    uid_t real, effective, saved;
    if (getresuid(&real, &effective, &saved) != 0) {
        perror("getresuid");
        return 1;
    }
    printf("real=%u effective=%u saved=%u\n", real, effective, saved);
    return 0;
}
```

This program calls `getresuid`, which writes the real, effective, and saved user identifiers into the three variables. It then prints them. Compile with `gcc -Wall cred_demo.c -o cred_demo` and run in a lab. The expected output is one line with three numbers. For an ordinary user they are usually the same; for a set-user-identification program the effective and saved values differ. Prefer the shell commands below for quick inspection because they are clearer.

## Capabilities

Capabilities divide root power into about forty named units. Examples include `CAP_NET_BIND_SERVICE`, which permits binding to ports below 1024; `CAP_DAC_OVERRIDE`, which bypasses file permission checks; `CAP_SYS_ADMIN`, a broad capability that covers many administrative operations; and `CAP_SYS_PTRACE`, which permits inspecting other processes.

A process has three capability sets:

- Permitted set. The capabilities the process may use.
- Effective set. The capabilities currently active in checks.
- Inheritable set. The capabilities that may pass to a child across exec.

Exec recalculates capabilities using a formula involving the file's capability sets. A file may carry capabilities in extended attributes, which lets a program gain one narrow capability without becoming fully root. This is more secure than a set-user-identification binary because the program gets only what it needs.

```bash
getcap /usr/bin/ping
getpcaps $$
capsh --print
```

`getcap` reads file capabilities. On many distributions `ping` carries `cap_net_raw`, which lets it send raw packets without full root. `getpcaps` reports the capabilities of a process; `$$` is the current shell. `capsh --print` prints the current capability state in a readable form. The expected output is a list of capability names and bounding sets. Some commands require the libcap package.

Security relevance is high. A capability such as `CAP_DAC_OVERRIDE` in the wrong hands defeats file permissions. `CAP_SYS_PTRACE` allows reading another process's memory. `CAP_SYS_MODULE` allows loading kernel modules, which is effectively total control. Auditing file capabilities is a standard hardening step, and unexpected capabilities on a binary are a detection signal. See `05-Linux-and-Ethical-Hacking-Tools/` for capability auditing scripts.

## Filesystem Identifiers

The filesystem user identifier and filesystem group identifier are used for a few specific checks. They determine ownership of newly created files in some situations and affect mandatory locking. They normally match the effective identifiers but can differ after certain operations. They are a detail that matters more to kernel developers than to most administrators, but they appear in `/proc/<pid>/status` and in audit records, so recognising them helps.

## The Security Context

A Linux security module can attach a label to a process and enforce mandatory access control. SELinux uses contexts such as `system_u:system_r:httpd_t:s0`. AppArmor uses profile names. The kernel consults the module on each relevant operation, and the module may deny an action even when the user identifier would allow it.

This layer is independent of the traditional credential fields. A root process confined by SELinux may still be denied access to a file. This is why mandatory access control is valuable: it limits the damage of a compromised privileged process. See `06-Operating-System-Security/Linux-Security/` for SELinux and AppArmor notes.

## The Credential Diagram

```mermaid
flowchart TD
    A["Process requests an operation"] --> B["Kernel reads credentials"]
    B --> C["Effective UID and GID"]
    B --> D["Supplementary groups"]
    B --> E["Capability sets"]
    B --> F["Security module context"]
    C --> G["Access decision"]
    D --> G
    E --> G
    F --> G
    G --> H["Allowed"]
    G --> I["Denied and audited"]
```

The diagram shows that a single access decision combines several credential components. This is why focusing only on user identifier gives an incomplete picture. A process may be root but lack a needed capability in its effective set, or it may have the identifier but be blocked by a security module.

## Credentials Across Fork and Exec

Fork copies credentials from parent to child. Both tasks point to the same credential structure until one changes it. Exec may change credentials if the executable is set-user-identification or set-group-identification, or if the file has capabilities. Otherwise the credentials carry over.

This behaviour has two practical consequences. First, a child started by a privileged process may itself be privileged unless the parent drops credentials before fork. Second, a privileged program that execs a helper must consider what the helper inherits. Safer programs explicitly reset identifiers and capabilities before the exec.

A typical privilege-dropping sequence in a privileged daemon is:

1. Verify that the current effective identifier is root or that the needed capability is present.
2. Set supplementary groups to the target user's groups.
3. Set the real, effective, and saved group identifiers to the target group.
4. Set the real, effective, and saved user identifiers to the target user.
5. Clear all capabilities from the effective and permitted sets.
6. Verify that privilege cannot be regained by attempting a privileged operation that should fail.

Order matters. Once all three user identifiers are changed to an unprivileged value, the process cannot set them back. That is the point of the operation.

## Practical Inspection

Show your current identity and groups:

```bash
id
```

The expected output lists uid, gid, and groups with numeric identifiers and names. No privilege is required.

Show credential fields from the process status file:

```bash
grep -E '^(Uid|Gid|Groups|Cap|Seccomp|NoNewPrivs)' /proc/self/status
```

The expected output is several lines with numeric identifiers, capability hex values, and security flags. The `CapInh`, `CapPrm`, and `CapEff` lines show the inheritable, permitted, and effective capability masks. The `NoNewPrivs` flag indicates that the process cannot gain new privileges through exec, a useful sandboxing setting.

List file capabilities in a directory:

```bash
getcap -r /usr/bin 2>/dev/null | head -20
```

`-r` recurses through the directory. Standard error is discarded to avoid permission noise. `head` limits the output. The expected result is a list of files with capabilities. Compare it with your organisation's baseline.

> [!warning]+
>
> Do not remove capabilities from system binaries on a production host without testing. Tools such as `ping` rely on them. Experiment only in a disposable virtual machine.

## Security Analysis

Credential attacks aim to give a process more authority than intended.

Set-user-identification abuse. A poorly written set-user-identification program that passes attacker-controlled input to a shell can execute commands as root. The kernel gave the program credentials correctly; the program misused them.

Capability abuse. A binary with a broad capability such as `CAP_SYS_ADMIN` becomes a high-value target. If it has a memory corruption flaw, the attacker gains that capability. Narrow capabilities reduce the impact.

Inheritance leaks. A privileged parent that forks without dropping credentials or closing descriptors passes power to a child. If the child runs untrusted code, the power is available to the attacker.

Credential confusion. Code that checks the real identifier but acts on the effective identifier, or vice versa, can make wrong decisions. Use the effective identifier for access decisions and the real identifier for ownership display.

## Advanced Perspective

Linux stores credentials in an immutable-like structure with reference counting. Changing a credential creates a new structure and updates the task pointer, which avoids races where two threads see a half-changed credential. The kernel also provides a credential-guarded mechanism for operations that need a different identity for a short time, such as `override_creds` used by filesystems and overlay mounts.

User namespaces (covered in [[Linux-Namespaces-Process]]) add a mapping layer. A user identifier inside a namespace may correspond to a different identifier outside it. A process can be root inside its namespace while remaining an ordinary user on the host. This is the basis of rootless containers, and it complicates credential interpretation across boundaries.

No-new-privileges is a flag set with `prctl`. Once set, exec cannot increase privileges through set-user-identification bits or file capabilities. It is widely used in sandboxes and service hardening. Checking `NoNewPrivs` in `/proc` is a quick way to see whether a process has this protection.

> [!important]+
>
> Credentials are evaluated at the moment of the access check. Revoking a credential does not undo actions already taken, which is why early privilege dropping matters more than late cleanup.

## Troubleshooting Credential Problems

When a program cannot access a file that its user should reach, check four things: the effective identifier, the supplementary groups, the capability sets, and the security-module context. A process may have the expected user name but lack a group because group changes require a new login or a dedicated call. A root process may lack a capability because its effective set was cleared.

When a program unexpectedly has privilege, inspect the set-user-identification bit and file capabilities on its executable. Both can grant authority without any login event. Compare the file with a known baseline hash before deciding it is legitimate.

> [!note]+
>
> Credential changes take effect at the next access check. Actions already performed are not undone by later privilege dropping.

## Defensive Checklist

Use this list when reviewing a privileged program on Linux.

- Confirm that set-user-identification bits are present only where needed.
- List file capabilities and investigate any value that is not on the baseline.
- Check that privilege is dropped before any code handles untrusted input.
- Verify that the no-new-privileges flag is set for sandboxed services.
- Inspect the security context to see whether a mandatory policy confines the process.
- Ensure that command lines and environment variables contain no secrets.
- Review audit logs for unexpected identity changes.

Each item maps to a field described in this note. Together they reduce the chance that a compromised process inherits more authority than intended.

## Summary

Process credentials are the kernel's security identity for a task. Linux tracks real, effective, and saved user and group identifiers, supplementary groups, capability sets, filesystem identifiers, and a security module context. Access decisions combine all of them. Fork copies credentials; exec may change them through set-user-identification bits or file capabilities. Privilege dropping changes all three identifiers so power cannot be regained. Inspect credentials with `id`, `/proc/<pid>/status`, `getcap`, and `capsh`. User namespaces and no-new-privileges add advanced layers. Windows uses access tokens instead, covered next.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [setuid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setuid.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [prctl(2) — Linux manual page](https://man7.org/linux/man-pages/man2/prctl.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [user_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: credentials](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6 Least Privilege](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
