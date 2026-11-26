---
title: Linux Capabilities Privilege Escalation
aliases:
  - Linux Capabilities PE
  - File Capabilities Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - linux
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Linux Capabilities Privilege Escalation

> [!info]+ Key idea
>
> Linux capabilities divide root's authority into named powers. A process or a file can hold a capability without holding user identifier zero. Escalation analysis asks which capabilities are effective and whether one grants more authority than the account should have.

> [!warning]+ Authorization boundary
>
> Inspect capabilities only in an authorized lab. Do not use a capability to read protected files, alter real services, or access systems outside the lab boundary.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, masks, and output shapes are illustrative and were not executed on a live host.

Capabilities were introduced to reduce the need for set-user-ID root programs. Instead of giving a program full root identity, an administrator can grant only the power it needs, such as binding a privileged port or creating raw sockets. A misconfigured capability can still cross a privilege boundary. This note explains the capability sets, the file capability mechanism, the native enumeration commands, and a safe lab validation pattern. [[Linux-Privilege-Model]] gives the full credential transition; [[Linux-Capabilities-PE]] complements [[SUID-and-SGID-PE]] because both delegate authority at execution time.

## 1. Fundamentals

### What a capability is

A capability is a token of authority for a specific kernel operation. Examples include `CAP_NET_BIND_SERVICE`, which allows binding to ports below 1024; `CAP_NET_RAW`, which allows raw sockets; `CAP_DAC_OVERRIDE`, which bypasses file permission checks; and `CAP_SETUID`, which allows changing user identifiers. The full list is documented in the capabilities manual page.

A capability is not a file permission and not a user right in the Windows sense. It is a property of a process or of an executable file. The kernel checks capabilities at particular system call boundaries. A process with `CAP_DAC_OVERRIDE` can read a root-owned file with mode 0600 without becoming root.

### Why capabilities exist

Before capabilities, a daemon that needed one privileged operation had to run as root or be installed as a set-user-ID root binary. Both choices gave far more authority than needed. Capabilities allow fine-grained delegation. A web server can bind port 80 without gaining the right to change user identifiers. A network tool can open raw sockets without full root.

Fine-grained authority is still authority. `CAP_DAC_OVERRIDE` is close to full file access. `CAP_SETUID` can change identity. `CAP_SYS_ADMIN` is broad and often treated as equivalent to root for many operations. `CAP_SYS_PTRACE` can inspect and control other processes. A tester should treat powerful capabilities as privilege escalation results.

### File capabilities

A file can carry capabilities in an extended attribute. When an executable with file capabilities runs, the kernel adds those capabilities to the process according to inheritance rules. This is similar to the set-user-ID mechanism but grants specific powers instead of an identity change. The `getcap` command reads file capabilities. The `setcap` command sets them, normally as root.

A file with `cap_net_bind_service=ep` grants that capability to the effective and permitted sets of the new process. The letters describe sets: effective, permitted, inheritable. A tester who sees such a file should ask whether the program needs that power and whether the program can be redirected to use it for another purpose.

### Process capability sets

Each process has five capability sets. Inheritable capabilities can be passed across an execution. Permitted capabilities are the ones the process may use. Effective capabilities are the ones actually checked by the kernel. Bounding capabilities limit what can be gained. Ambient capabilities are automatically added to permitted and effective sets for a non-privileged execution under certain conditions.

The distinction between permitted and effective matters. A capability in the permitted set but not the effective set is available to be enabled but is not currently used. A program can raise a permitted capability into the effective set with a system call. An attacker with code execution inside such a process may be able to raise it. Record both sets when analyzing.

## 2. Core theory

### The execution transition

When a process executes a new program, the kernel computes new capability sets from the old sets and the file sets. The rules consider whether the executable is privileged, whether it has file capabilities, and whether securebits are set. A simplified description is:

1. Permitted and effective are recalculated from the file's permitted and effective flags.
2. Inheritable is intersected with the process bounding set.
3. Ambient is preserved only under specific conditions.
4. The bounding set caps what any child can gain.

This is why a file capability may or may not take effect depending on the calling process and system settings. [[Linux-Privilege-Model]] shows the transition in context. A tester should not assume that `getcap` output alone proves the capability is effective at runtime.

### Capabilities versus UID 0

A process with UID 0 usually has a full effective capability set. But a process can hold UID 0 with a reduced capability set, or hold UID 1000 with a powerful capability. Neither representation is complete. Always check both identity and capabilities. `id` gives the first, `/proc/self/status` gives the second.

Container runtimes use this distinction heavily. A container may run as root inside a namespace with only a small capability set, which reduces the risk of host compromise. [[Container-Privilege-Boundaries]] covers that model.

### Powerful capabilities

Some capabilities deserve special attention in a lab analysis:

- `CAP_DAC_OVERRIDE`. Bypasses discretionary file permission checks.
- `CAP_DAC_READ_SEARCH`. Bypasses file read and directory search checks.
- `CAP_SETUID` and `CAP_SETGID`. Change identity.
- `CAP_SYS_ADMIN`. Broad administrative operations, often equivalent to root in practice.
- `CAP_SYS_PTRACE`. Inspect and control other processes.
- `CAP_SYS_MODULE`. Load and unload kernel modules, which implies kernel-level power.
- `CAP_NET_RAW`. Create raw sockets, useful for network scanning and spoofing.
- `CAP_CHOWN`. Change file ownership.

A capability is not automatically a finding. The tester must show that a subject outside the intended trust boundary holds it or can cause a process to hold it.

### Securebits

Securebits are kernel flags that change how capabilities and UID transitions interact. They can prevent a root process from regaining capabilities it dropped, or force capabilities to be retained across user identifier changes. A hardened service may use securebits to make privilege dropping irreversible. A tester who sees surprising behavior after a transition should check securebits in the process status.

## 3. Technical internals

### Reading file capabilities

Illustrative lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
getcap -r / 2>/dev/null
getcap /usr/bin/lab-tool
find / -xdev -type f -exec getcap {} + 2>/dev/null
```

`getcap -r /` scans recursively from the root directory. `getcap <path>` reads one file. The `find` variant limits the scan to one filesystem and passes found files to `getcap`. `2>/dev/null` suppresses permission-denied lines. Expected output is a list of paths with capability strings such as `cap_net_bind_service=ep`. Interpretation asks whether the capability matches the program's purpose. A network tool with `CAP_NET_RAW` may be intentional. A general-purpose interpreter with `CAP_SETUID` is suspicious.

Common errors include a missing `getcap` because the `libcap` tools are not installed, and long scan times on large filesystems. Limitations include overlay mounts and filesystems that do not support extended attributes.

### Reading process capabilities

```bash
# Illustrative commands. NOT_TESTED on a live host.
cat /proc/self/status | grep -E '^Cap'
cat /proc/1/status | grep -E '^Cap'
grep -E '^Cap' /proc/<pid>/status
```

`/proc/<pid>/status` exposes capability sets as hexadecimal masks. The fields are `CapInh`, `CapPrm`, `CapEff`, `CapBnd`, and `CapAmb`. A value of `0000000000000000` means no capabilities in that set. A full mask often appears on root processes. Interpretation requires decoding the mask against capability numbers, which are documented in the manual page. For a beginner, a practical approach is to compare a standard user process with a root process and note the difference.

Expected output is five lines per process. Common errors include permission denied when reading another user's process status. Limitations include container namespace views that show capabilities relative to the container, not the host.

### Safe lab demonstration

The following lab-only program prints its real and effective user identifier and its effective capability mask. It then attempts to create a raw socket, which requires `CAP_NET_RAW`. It does not send traffic and does not access another host.

```c
/* Illustrative lab-only program. NOT_TESTED. Compile in a disposable VM. */
#include <stdio.h>
#include <unistd.h>
#include <sys/socket.h>

int main(void) {
    int s = socket(AF_INET, SOCK_RAW, 1);
    printf("real uid: %ld effective uid: %ld\n",
           (long)getuid(), (long)geteuid());
    if (s < 0) {
        perror("raw socket without capability");
    } else {
        printf("raw socket created\n");
        close(s);
    }
    return 0;
}
```

Build and grant the capability as root in the lab:

```bash
# Illustrative lab-only commands. NOT_TESTED.
gcc -o /usr/local/bin/lab-cap-demo lab-cap-demo.c
setcap cap_net_raw+ep /usr/local/bin/lab-cap-demo
getcap /usr/local/bin/lab-cap-demo
```

`setcap cap_net_raw+ep` adds the capability to the effective and permitted file sets. Expected `getcap` output shows `cap_net_raw=ep`. A standard lab user runs the program. Expected output prints a non-zero real identifier, the same effective identifier, and a successful raw socket creation. Interpretation: the file capability granted a specific power without changing user identity. Common errors include an unsupported filesystem, a missing `setcap` tool, or a container runtime that drops the capability at launch. Limitations include kernel hardening that restricts raw sockets in namespaces.

### Checking bounding set and ambient capabilities

A service may intentionally drop capabilities from its bounding set so children cannot gain them. Reading `CapBnd` shows this. Ambient capabilities are a newer feature that preserves capabilities across execution of non-privileged programs. A process with an unexpected ambient set may pass power to children that should not have it. Record all five sets for a complete picture.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine. Install the `libcap` tools so `getcap` and `setcap` exist. Create one standard lab account. Snapshot the machine. Define exactly which file will receive a capability and which harmless operation it will demonstrate.

### Step-by-step workflow

1. Record identity and distribution with `id` and `cat /etc/os-release`.
2. List file capabilities with `getcap -r /`.
3. List process capabilities for the current shell with `/proc/self/status`.
4. For each capability-bearing file, record path, owner, capability string, and purpose.
5. Form a hypothesis for any capability that seems broader than needed.
6. Validate with the harmless raw socket program or a marker-based program.
7. Record identity and capability output before and after.
8. Restore the snapshot.

### Expected output and interpretation

Expected output from the demonstration is a printed identity that does not change and a successful privileged operation. That is the key difference from SUID. The finding should state that the file capability granted authority beyond the intended account context, describe the specific capability, and show the observed effect. If the capability matches the program's documented purpose and the program is protected, the result is not a finding.

### Common errors

- `getcap` returns nothing on a system without file capabilities in use. That is a valid clean result.
- `setcap` fails with an operation not supported error on certain filesystems. Record the filesystem from `mount`.
- A raw socket is created but no capability is shown. Check whether the process already holds the capability through its ambient set.
- A capability appears in permitted but not effective. A program may need to raise it; do not assume it is active.
- Container launch options drop capabilities after `setcap`. Record the runtime configuration.

## 5. Advanced practice

### Capability reduction as hardening

A mature host reduces the SUID set by replacing programs with narrowly scoped file capabilities. The reverse also occurs: a capability that is too broad can be replaced by a sudo rule with logging. When recommending a change, name the alternative and test it in the lab. Removing `CAP_DAC_OVERRIDE` from a tool that only binds a port is a safe reduction.

### Chaining with other classes

A file with `CAP_SETUID` can be a path to identity change. A file with `CAP_DAC_OVERRIDE` can read protected configuration that reveals another path. A process with `CAP_SYS_PTRACE` can inspect a privileged process. Each of these chains starts with capability enumeration and continues in another note. Document each link.

### Automation with enumeration scripts

LinPEAS and Linux Smart Enumeration list capabilities with `getcap` and inspect `/proc` status fields. [[LinPEAS-and-Linux-Smart-Enumeration]] explains interpretation. A script may report a common capability as interesting. Verify against the program's purpose and the lab baseline.

### Measurement after remediation

After the owner removes an unnecessary capability, rerun `getcap` on the same path and rerun the harmless demonstration. The operation should fail with a permission error. Confirm that the program's legitimate function still works. Record both observations.

## Detection

Useful signals include setting a capability on a new file, a process gaining a capability it did not have at launch, an unexpected ambient capability, and a standard user executing a capability-bearing binary from a writable directory. `auditd` can watch changes to extended attributes and executions of files with capabilities. File integrity monitoring can detect new capability assignments. Central logs prevent local tampering. Baseline the expected capability set so alerts are meaningful. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Grant only the capabilities a program needs. Use `setcap` with the narrowest set rather than SUID root where practical. Remove capabilities from files that do not need them. Drop bounding and ambient capabilities in services that do not require them. Use securebits to make privilege dropping irreversible where appropriate. Keep capability-bearing binaries in protected directories. Review capabilities after package updates. In containers, drop all capabilities and add back only the few required. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove capabilities added during the lab with `setcap -r` on the exact path. Delete the demonstration program and any socket artifacts. Restore the snapshot. Confirm that no unexpected capability-bearing files remain. Keep only approved evidence. Report any unreverted change.

## Summary

Capabilities split root authority into named powers. Enumerate file capabilities with `getcap` and process capabilities through `/proc/<pid>/status`. A powerful capability in the wrong hands is a privilege boundary crossing even without UID 0. Validate with harmless lab programs, record the exact capability, and restore the environment.

## Mapping capability masks to names

The hexadecimal masks in `/proc/<pid>/status` are compact but hard to read. Each bit position corresponds to a capability number documented in the manual page. A beginner can use a simple method without memorizing the map. First, compare the mask of a standard user shell, which is usually zero, with the mask of a root process, which is usually a wide value. Second, use a lab tool or a short script to decode individual bits, then check the decoded name against the list in the manual page. Third, record both the mask and the decoded names in the evidence note.

A decoded effective set is more important than a decoded permitted set. A capability in the effective set is currently usable by the kernel checks. A capability only in the permitted set may be raised by code inside the process, which matters if the tester already has code execution there. The bounding set shows what the process can pass to children. The ambient set shows what is automatically added across execution. A surprising ambient capability is often a better finding than a surprising permitted capability because it silently spreads.

## Worked capability findings

Case one: a lab network tool has `cap_net_raw=ep`. The tool's documented purpose is packet capture. The effective capability is appropriate and the binary is in a protected directory. Conclusion: expected configuration, not a finding. The tester records the check so a later reviewer knows it was considered.

Case two: a custom lab binary in a user-writable directory has `cap_setuid=ep`. The binary's documented purpose does not require identity changes. The lab demonstration shows a child process with a changed effective identifier. Conclusion: vertical escalation with root cause in capability assignment and directory permission. Remediation removes the capability and protects the directory.

Case three: a service drops most capabilities but retains `CAP_DAC_READ_SEARCH` in its effective set. The service does not need to read arbitrary files. The finding is narrow but real: the service can read protected configuration. Remediation removes the capability and verifies service function.

## Practice questions for the lab

1. Run `getcap -r /` in a clean lab image and record every result. Which entries have a documented purpose, and which need further review?
2. Compare `/proc/self/status` for a standard user shell and a root shell. List the five capability sets for each and explain the difference in your own words.
3. Create the harmless raw socket program in the lab, grant `cap_net_raw=ep`, run it as a standard user, and explain why the user identifier did not change.
4. Remove the capability with `setcap -r` and rerun the program. Record the exact error and explain which check produced it.
5. A file has a capability but is stored on a mount with `nosuid`. Predict the observed behavior, then test it in the lab.
6. Review a container runtime configuration and list which capabilities are dropped and which are retained. Explain the relationship to host privilege.

## Limitations and uncertainty

Capability behavior varies with kernel version, filesystem support, and container runtime configuration. A result that appears in one lab image may not reproduce in another. State the kernel release and distribution in the evidence. If a result cannot be reproduced, mark it as environment-dependent rather than confirmed. The validation label at the top of this note applies to every command shown.

## References

- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [getcap(8) — Linux manual page](https://man7.org/linux/man-pages/man8/getcap.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [setcap(8) — Linux manual page](https://man7.org/linux/man-pages/man8/setcap.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [socket(2) — Linux manual page](https://man7.org/linux/man-pages/man2/socket.2.html) — Linux man-pages project. Accessed 2026-11-26.
- [Docker security — Docker documentation](https://docs.docker.com/engine/security/) — Docker. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
