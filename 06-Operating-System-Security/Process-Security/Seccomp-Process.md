---
title: Seccomp Filtering in Linux Process Security
aliases:
  - Seccomp Process
  - Secure Computing Mode
tags:
  - operating-system-security
  - process-security
  - isolation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Seccomp Filtering in Linux Process Security

> [!info]+ Key idea
>
> Seccomp is a kernel feature that restricts which system calls a process may make. It reduces the attack surface available to compromised code and is a standard layer in containers and browsers.

## Introduction

A process reaches the kernel through system calls. Even with private memory and correct credentials, a process can call thousands of kernel entry points. Many of those calls are irrelevant to a typical application but may contain bugs. Seccomp, short for secure computing mode, lets a program tell the kernel to allow only a small set of system calls. Everything else is blocked.

This is a powerful reduction of attack surface. A web server that only needs to read sockets and files does not need to load kernel modules or create raw sockets. If an attacker gains code execution in that server, seccomp prevents them from using the unwanted calls. The attack may still damage the application, but it cannot reach the rest of the kernel.

Seccomp does not inspect arguments in its basic form. It filters by system call number and optional architecture. The more advanced form uses a small kernel virtual machine program to inspect arguments. Both are covered below.

This note explains seccomp modes, how filters are built, how to apply them, and their limitations. Related notes cover [[Process-Isolation]] and [[Linux-Namespaces-Process]].

## Seccomp Modes

A process has one of three seccomp modes, visible in `/proc/<pid>/status`.

Mode 0, disabled. No filter is installed. This is the default for ordinary programs.

Mode 1, strict mode. The process may call only `read`, `write`, `exit`, and `sigreturn`. Any other call causes the kernel to terminate the process with `SIGSYS`. This mode is extremely restrictive and is rarely used by general applications because it breaks library behaviour.

Mode 2, filter mode. The process supplies a Berkeley Packet Filter program that the kernel evaluates for each system call. The program returns an action such as allow, reject, trap, or errno. This is the mode used in practice.

```bash
grep Seccomp /proc/self/status
```

The expected output is a line such as `Seccomp: 0` for a normal shell. A process inside a container often shows `2`, indicating a filter. Reading needs no privilege.

## Filter Actions

A filter program can return several actions.

- `SECCOMP_RET_ALLOW` permits the call.
- `SECCOMP_RET_ERRNO` blocks the call and returns a specified error number to the caller. This is useful because the application can handle the error gracefully.
- `SECCOMP_RET_TRAP` sends a `SIGSYS` signal with synthetic information, which lets a supervisor emulate the call.
- `SECCOMP_RET_KILL_THREAD` terminates the calling thread.
- `SECCOMP_RET_KILL_PROCESS` terminates the whole process.

Most container runtimes use errno or kill actions. A browser might use trap so a supervisor can implement a safe subset of an operation.

Filters are cumulative. Once installed, a process can add more restrictive filters but cannot remove them. This property is called no-upgrade: the kernel guarantees that restrictions only tighten. A program can therefore install a base filter early and tighten it further after setup.

## How a Filter Works

The filter is a classic Berkeley Packet Filter, abbreviated BPF, program. Despite the name, it is not limited to network packets; it is a small bytecode program evaluated by a kernel interpreter. The program reads fields from the system call context, such as the call number and architecture, and returns an action.

A typical filter does the following:

1. Check the architecture to avoid confusion between different system call tables.
2. Load the system call number.
3. Compare it against an allow list.
4. Return allow for listed calls and an error for everything else.

Tools such as `libseccomp` provide a high-level API so developers do not write bytecode by hand. Container runtimes load a default profile that allows a few hundred calls and denies the rest.

```bash
grep -E '^(Seccomp|NoNewPrivs|CapEff)' /proc/self/status
```

This shows the seccomp mode, the no-new-privileges flag, and effective capabilities together. These three fields give a quick picture of a process's sandbox level. In a hardened container the mode should be 2, no-new-privileges should be 1, and capabilities should be a small mask.

## Installation and Lab Example

Installing a seccomp filter requires the `CAP_SYS_ADMIN` capability or the no-new-privileges flag set beforehand. A simple C example using libseccomp is safest for a lab.

```c
#include <seccomp.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_ALLOW);
    if (ctx == NULL) {
        return 1;
    }
    if (seccomp_rule_add(ctx, SCMP_ACT_ERRNO(EPERM),
                         SCMP_SYS(socket), 0) != 0) {
        seccomp_release(ctx);
        return 1;
    }
    if (seccomp_load(ctx) != 0) {
        seccomp_release(ctx);
        return 1;
    }
    printf("seccomp filter installed\n");
    seccomp_release(ctx);
    return 0;
}
```

The program starts from a default allow policy, adds a rule that returns `EPERM` for the `socket` system call, and loads the filter. After loading, any attempt to create a socket in that process fails. Compile with `gcc seccomp_demo.c -o seccomp_demo -lseccomp` after installing libseccomp development headers. The expected output is the message. This is safe in a lab. It requires the development package and appropriate privileges or the no-new-privileges flag.

To observe the filter from outside:

```bash
grep Seccomp /proc/<pid>/status
```

Replace `<pid>` with the process identifier reported while the demo runs. The expected output should show mode 2. If the program exits too quickly, add a `sleep` call before the end so there is time to inspect it.

> [!warning]+
>
> Do not apply a restrictive seccomp filter to a shell you need. A filter that blocks `execve` or `fork` can make the session unusable. Test in a disposable virtual machine.

## The Filter Flow Diagram

```mermaid
flowchart TD
    A["User code calls system call"] --> B["Kernel entry"]
    B --> C["seccomp filter evaluated"]
    C --> D["Action allow"]
    C --> E["Action errno"]
    C --> F["Action kill"]
    D --> G["Normal syscall handling"]
    E --> H["Error returned to caller"]
    F --> I["Process terminated"]
```

The diagram shows that filtering happens before normal system call handling. This is important: a blocked call never reaches the kernel subsystem that might contain a bug. That is the source of seccomp's security value.

## Security Analysis

Seccomp limits what compromised code can do. It does not make code safe.

Attack surface reduction. A filter that blocks `ptrace`, `process_vm_writev`, and `socket` stops common injection and command-and-control steps. This is why containers and browsers use seccomp profiles.

Kernel exploit containment. Many kernel vulnerabilities are reachable only through specific system calls. If the call is blocked, the vulnerability cannot be triggered from that process. This is a form of virtual patching, though it should not replace real patches.

Limitations. Seccomp cannot inspect file paths or most arguments in its common form. A process allowed to call `openat` can open any file its credentials permit. Seccomp also does not restrict operations that do not use system calls, such as reading shared memory already mapped. It does not protect against pure computation bugs or logic flaws.

Filter bugs. An overly broad filter provides little protection. A too-narrow filter breaks the application. Profiles need testing against real workloads.

> [!note]+
>
> Seccomp is one layer. Combine it with capabilities, namespaces, read-only filesystems, and mandatory access control for meaningful containment.

## Practical Inspection in Containers

Docker applies a default seccomp profile that blocks a set of dangerous system calls.

```bash
docker run --rm alpine grep Seccomp /proc/self/status
```

This runs a temporary Alpine container and prints its seccomp mode. The expected output is `Seccomp: 2` on a default Docker installation. If Docker is not installed, skip this exercise. Do not run a container with `--security-opt seccomp=unconfined` except in a controlled lab, because that removes the filter.

Kubernetes allows a seccomp profile to be specified in a pod security context. Auditing these profiles is part of cluster hardening. A pod without a profile inherits the runtime default, which may vary by version.

## Common Mistakes and Misconceptions

A seccomp filter is not a firewall. It does not examine network traffic; it controls system calls. Network policy or firewall rules handle traffic.

A filter installed by one process applies to that process and its descendants. This is useful for containers but surprising in a shell: a child inherits the restriction.

Seccomp does not check arguments unless the filter is written to do so. The common allow-list approach filters by call number only. Developers should not assume that a permitted call is safe with any arguments.

## Advanced Perspective

Seccomp filters are evaluated by an in-kernel interpreter that must be extremely careful about correctness. The architecture check in a filter prevents an attacker from bypassing the rules by switching to a different system call ABI with different numbers. Modern filters also handle the `seccomp` system call itself so a process cannot install a conflicting filter.

Container runtimes generate profiles from JSON descriptions using libseccomp. The default Docker profile is based on the observation that a typical container does not need kernel module loading, raw sockets, or clock changes. Custom profiles are used when an application needs a call that the default blocks.

Research into seccomp focuses on reducing bypasses and on generating correct profiles automatically. Static analysis of a binary can reveal which system calls it uses, but dynamic analysis in a staging environment is more reliable because libraries may call unexpected entry points.

## Historical Background

Seccomp was added to Linux in 2005 as a simple way to reduce the kernel attack surface. The original strict mode allowed only four system calls and was designed for programs that perform computation with a fixed set of operations. It was correct but too restrictive for ordinary applications.

Filter mode arrived in 2012 with the addition of a classic BPF program that could inspect system call numbers and arguments. This made seccomp practical for general software. Container runtimes adopted it quickly because it allowed a broad but bounded set of calls. Docker introduced a default profile that blocks calls associated with privilege escalation and kernel modification.

Browsers were another early adopter. A renderer process that parses untrusted web content uses seccomp to prevent calls it does not need, such as `socket` or `ptrace`. This limits the damage of a memory-corruption bug in the renderer. Modern desktop and mobile platforms use similar sandboxing built on the same kernel feature.

## Common Mistakes and Misconceptions

Seccomp is not a firewall. It does not filter network packets; it filters calls from user code into the kernel. Network controls are a separate layer.

A filter applies to the calling process and all its descendants. Adding a filter inside a shell restricts every program launched from that shell. This surprises people who expect the filter to apply only to one program.

Seccomp does not validate arguments unless the filter is written to do so. A typical allow list checks only the call number. A permitted call can still be dangerous with unexpected arguments, so application-level validation remains necessary.

Filters cannot be removed. They can only be made stricter. This is a deliberate guarantee, but it means that a test filter applied to an interactive shell cannot be undone without restarting the shell.

> [!warning]+
>
> Apply a test filter in a child process or a disposable virtual machine, never in the shell you are using for the rest of the session.

## Additional Lab Exercises

In an isolated Linux virtual machine, complete these exercises. First, write a small C program that installs a filter denying `socket` with an errno action, then attempts to create a socket and prints the error. Confirm that the error is `EPERM` and that other calls still work.

Second, install a filter that denies `fork` and observe that a child process cannot be created. Use `strace` to see the blocked call and the returned error.

Third, inspect `/proc/<pid>/status` while a filtered process runs and confirm that the seccomp field shows mode 2. Compare with a normal process showing mode 0. Clean up all test processes.

## Defensive Checklist

- Apply a seccomp filter to any process that handles untrusted input.
- Start from a default-deny profile and add only the calls the workload needs.
- Verify the architecture check in custom filters.
- Use errno actions where graceful failure is acceptable and kill actions where it is not.
- Combine seccomp with capability dropping and a read-only filesystem.
- Review container seccomp profiles when upgrading runtimes, because defaults change.

## Comparison with Other Sandbox Controls

Seccomp is one of several sandbox tools, and students often confuse their roles. Namespaces hide resources. Cgroups limit resource consumption. Capabilities divide privileged operations into fine-grained rights. Mandatory access control modules check labels on files and processes. Seccomp reduces the set of kernel entry points available to a process.

These mechanisms are complementary. A container that uses only seccomp can still read any file its credentials permit. A container that uses only namespaces can still call dangerous system calls. Strong isolation requires several layers with different strengths.

Windows has no direct seccomp equivalent. It reduces attack surface through job object restrictions, restricted tokens, and application containers. The underlying idea is the same: give a process only the operations it needs. The implementation differs because the system call interfaces of the two kernels are different.

## Troubleshooting Seccomp Problems

When an application fails inside a container with an operation not permitted error, check the container's seccomp profile first. The runtime may be blocking a call the application needs. Look for audit records that name the blocked system call. Adjust the profile rather than disabling seccomp entirely.

When a custom filter behaves differently on two machines, compare kernel versions and architecture. Filter programs depend on system call numbers, which differ between architectures. A filter written for x86-64 may be wrong on ARM.

When a filter appears to have no effect, confirm that it was actually loaded and that the process observed is a descendant of the one that loaded it. Reading the seccomp field in `/proc/<pid>/status` settles the question quickly.

## Summary

Seccomp restricts the system calls a process may make. Strict mode allows four calls; filter mode uses a BPF program with actions such as allow, errno, trap, and kill. Filters are cumulative and never loosen. Inspect the mode in `/proc/<pid>/status`. Seccomp reduces attack surface and can block kernel exploits, but it does not inspect file paths or protect against logic flaws. Combine it with namespaces, cgroups, capability dropping, and mandatory policy. Test filters only in isolated labs.

## References

- [seccomp(2) — Linux manual page](https://man7.org/linux/man-pages/man2/seccomp.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Seccomp BPF — Linux kernel documentation](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [libseccomp documentation](https://github.com/seccomp/libseccomp) — libseccomp project. Accessed 2026-11-25.
- [Docker seccomp profiles](https://docs.docker.com/engine/security/seccomp/) — Docker. Accessed 2026-11-25.
- [Kubernetes seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/) — Kubernetes. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [prctl(2) — Linux manual page](https://man7.org/linux/man-pages/man2/prctl.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1611 Escape to Host](https://attack.mitre.org/techniques/T1611/) — MITRE. Accessed 2026-11-25.
