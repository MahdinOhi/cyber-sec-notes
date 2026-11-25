---
title: Process Isolation
aliases:
  - Process Isolation
tags:
  - operating-system-security
  - process-security
  - isolation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Isolation

> [!info]+ Key idea
>
> Process isolation is the set of hardware and kernel mechanisms that keep one process from reading or changing another. It combines virtual memory, privilege modes, credentials, and optional sandboxes such as namespaces and seccomp.

## Introduction

Modern computers run many programs at once, often from different users and different trust levels. Process isolation is what makes this safe. It is not one feature but a stack of cooperating layers: the CPU enforces privilege modes, the memory management unit enforces private address spaces, the kernel mediates every system call, and credentials decide what each process may access.

When isolation works, a compromised browser tab cannot read the password manager, and a malicious program cannot modify the operating system kernel. When isolation fails, the result is a serious vulnerability. Understanding the layers helps you reason about both the defences and the ways attackers try to cross them.

This note explains the isolation stack, the boundaries it creates, the mechanisms that implement it, and how to verify it in a lab. Related notes cover the individual mechanisms: [[Linux-Namespaces-Process]], [[Cgroups-Process]], [[Seccomp-Process]], and [[Protected-Processes]].

## The Isolation Stack

Isolation begins in hardware and continues in the kernel.

Layer one is privilege modes. The CPU supports user mode and kernel mode. User-mode code cannot execute privileged instructions or access kernel memory. Only a controlled entry point, such as a system call or interrupt, can switch to kernel mode. This is described in [[Process-and-Thread-Fundamentals-OS]].

Layer two is virtual memory. Each process has its own page tables (data structures that map virtual addresses to physical memory with permission bits). The memory management unit, abbreviated MMU, translates addresses on every access and checks permissions. A process cannot name another process's memory because the corresponding virtual addresses are not mapped in its page tables. Attempting to do so produces a page fault, which the kernel handles as an invalid access.

Layer three is system-call mediation. Because user code must ask the kernel for privileged operations, the kernel can check each request. Opening a file, creating a socket, and signaling another process all pass through access checks.

Layer four is credentials. The kernel uses the process's identity to decide the result of those checks. On Linux this is the credential structure; on Windows it is the access token. See [[Process-Credentials-Process]] and [[Windows-Access-Tokens-Process]].

Layer five is mandatory policy. Security modules such as SELinux, AppArmor, and Windows mandatory integrity control can deny actions that credentials would allow. These policies cannot be changed by ordinary user code.

Layer six is application sandboxes. Namespaces narrow a process's view of the system, cgroups limit resources, seccomp filters system calls, and protected processes block external access. These are optional layers used for high-risk workloads.

## The Isolation Diagram

```mermaid
flowchart TD
    A["User program"] --> B["Privilege mode boundary"]
    B --> C["Virtual address space"]
    C --> D["System call interface"]
    D --> E["Credential access check"]
    E --> F["Mandatory policy check"]
    F --> G["Sandbox restrictions"]
    G --> H["Kernel resource"]
    E --> I["Denied"]
    F --> I
    G --> I
```

The diagram shows that a request passes through several gates. Each gate can deny the request independently. This layering is called defence in depth: a flaw in one layer does not automatically expose the resource. A process may have the right user identity but still be blocked by a security module or a seccomp filter.

## What Isolation Protects

Isolation protects several kinds of resources.

Memory. One process cannot read another's variables, stack, or heap. This protects secrets such as encryption keys. It also prevents one process from corrupting another's control flow.

Files. Access to files depends on credentials and policy. A process running as one user cannot read another user's private files unless permissions allow it.

Kernel state. User code cannot write kernel memory directly. Device drivers, which run in kernel mode, are a weak point because a flaw there can break the boundary.

Devices and capabilities. Access to cameras, microphones, and raw network sockets can be restricted through sandbox policies.

Resources. Cgroups limit how much CPU, memory, and input and output bandwidth a process may use. This prevents one process from starving others. It is a different kind of isolation, focused on availability rather than confidentiality.

Names and views. Namespaces give a process a private view of process identifiers, mount points, network interfaces, and users. A container appears to have its own machine even though it shares a kernel with the host.

## Boundaries Between Users

User separation is the oldest isolation boundary. Each user account has a distinct identity, and file permissions restrict access. On Linux, a process running as user A cannot normally signal or inspect a process of user B. On Windows, a standard user cannot read another user's profile.

This boundary is strong but not complete in practice. Processes running as the same user share the same authority. A compromised application therefore has access to everything that user can access. This is why modern systems add finer boundaries inside a single user account: browser sandboxes, application containers, and integrity levels.

Services are a special case. A service often runs as a dedicated account with a limited set of permissions. If the service is compromised, the attacker gains only that account's rights. This is why hardening guides recommend separate service identities rather than running everything as administrator or root.

## Boundaries Inside a Single Process

Isolation inside a process is weaker by design. Threads share memory, so a flaw in one thread affects all threads. This is covered in [[Process-and-Thread-Fundamentals-OS]].

Some runtimes create a managed sandbox inside a process. The Java virtual machine and the .NET runtime restrict what code may do through a security manager or code-access policy. Web browsers historically used similar in-process sandboxes. These mechanisms rely on software checks and are weaker than hardware-backed process boundaries. If the runtime itself is compromised, the sandbox can be bypassed.

Modern browsers moved to separate processes for site isolation. Each site runs in its own renderer process with a low-privilege token or a restricted user identifier. Communication with the browser process goes through a narrow interface. Compromise of one renderer does not give access to another site's data. This is a practical example of choosing process isolation over in-process checks.

## Verification in the Lab

Isolation can be demonstrated without exploiting anything.

On Linux, show that a process has its own address space:

```bash
sleep 60 &
pid=$!
sudo cat /proc/$pid/maps | head -10
```

The `maps` file lists the process's memory regions. A privileged read is shown here because another user's maps may be restricted. The expected output is a list of address ranges with permissions such as `r--p` and `rw-p`. Compare it with `/proc/self/maps` and observe that the ranges differ. See [[Linux-proc-Process]].

Demonstrate that an ordinary process cannot read kernel memory with a carefully written program that attempts an invalid access. Do not do this on a shared system; use a disposable virtual machine. A simpler and safer demonstration is to observe that user code cannot call kernel functions directly and must use system calls, shown with:

```bash
strace -e trace=openat,read /bin/echo lab
```

The expected output is the word `lab` plus system call lines showing `openat` and `read`. See [[strace]].

On Windows, show integrity levels with Process Explorer from Sysinternals in a lab virtual machine. The tool displays the integrity level column for each process. An elevated process shows High; a standard process shows Medium. Attempting to write to a higher-integrity object from a lower-integrity process is denied by the mandatory policy.

## Security Analysis

Isolation failures fall into categories.

Memory corruption. A buffer overflow can let an attacker change control flow inside a process. If the process is privileged, the attacker gains that privilege. Memory protections such as ASLR, DEP, and stack canaries raise the cost; see `06-Operating-System-Security/Memory-Protection/`.

Kernel boundary flaws. A vulnerable device driver can let user code affect kernel memory. Because drivers run in kernel mode, a flaw breaks the entire isolation stack. Driver signing and attack surface reduction help.

Improper handle permissions. A process that grants broad access to its handle lets another process read memory or inject code. See [[Process-Permissions]].

Sandbox misconfiguration. A container with a privileged mount, a broad capability, or a permissive seccomp filter may allow escape. The isolation is only as strong as its weakest setting.

Side channels. Even with correct logical isolation, timing and shared caches can leak information. Spectre and Meltdown showed that speculative execution can bypass software checks at the hardware level. Mitigations require both microcode and kernel changes.

> [!warning]+
>
> Do not attempt to bypass isolation on any system you do not own. All experiments belong in a disposable virtual machine or an authorised lab.

## Advanced Perspective

Isolation is measured by the principle of complete mediation (every access must be checked) and the reference monitor concept (a single, tamperproof mechanism that enforces policy). See `06-Operating-System-Security/Access-Control/` for these ideas. The kernel is the reference monitor for process resources; its code is protected by privilege modes.

Hardware support continues to evolve. Intel and AMD add features for trusted execution environments (isolated regions that protect code and data even from a compromised operating system). These environments create a boundary above the kernel, useful for secrets in cloud settings. They do not replace process isolation; they add a stronger layer for specific workloads.

Formal verification research has produced kernels with machine-checked proofs that certain isolation properties hold. These systems are used in high-assurance contexts. They remain specialised because verification is expensive and hardware support is complex.

## Historical Background

Isolation was not present in the earliest computers. Programs ran directly on the hardware, and one mistake could stop the entire machine. Batch systems introduced the idea of protecting the supervisor from user programs, but the mechanisms were primitive and often relied on convention rather than hardware.

The 1960s and 1970s established the modern model. Time-sharing systems needed to protect several users from each other, which drove the development of virtual memory and privilege modes. The reference monitor concept was formalised: a single mechanism that mediates every access, is tamperproof, and is small enough to verify. Multics and later Unix implemented these ideas in different ways.

Personal computers initially weakened isolation because early processors lacked privilege modes. Malware could write anywhere. The spread of protected-mode processors and operating systems such as Windows NT and modern Linux restored strong boundaries on desktop machines. Today isolation is expected even on phones, where each application runs under a distinct identity with a narrow set of permissions.

The history matters because each layer was added to solve a real failure. Privilege modes came from the need to protect the supervisor. Virtual memory came from the need to share a machine safely. Security modules came from the limitations of discretionary permissions. Sandboxes came from the realization that applications handle untrusted input and must be contained even when they are legitimate.

## Common Mistakes and Misconceptions

One mistake is thinking that isolation means a process cannot communicate with another. It can, but only through kernel-mediated channels. Communication is controlled, not forbidden. See [[IPC-OS]].

A second mistake is assuming that root or administrator is all-powerful. A root process in user mode still cannot bypass the memory management unit. Mandatory integrity control and security modules can deny a privileged process. Hardware-backed isolation can even restrict the operating system itself.

A third mistake is treating containers as virtual machines. A container shares the host kernel. Isolation comes from namespaces, cgroups, and seccomp, not from a separate kernel. A kernel flaw can cross the boundary in a way that would not cross a virtual machine boundary.

A fourth mistake is believing that isolation is binary. It is a spectrum. A single-user desktop has weaker boundaries than a multi-user server, which has weaker boundaries than a hardened sandbox. Good design chooses a level appropriate to the trust of the workload.

## Defensive Recommendations

Run untrusted workloads under dedicated identities with narrow credentials. Avoid sharing an account between a browser and a sensitive service.

Apply multiple layers to high-risk applications. A browser renderer might use a low-integrity token, a separate user identifier, a restricted seccomp filter, and limited file access. If one layer fails, others remain.

Verify sandbox settings rather than assuming defaults. Check namespace membership, capability sets, and seccomp mode before trusting a container. A single permissive flag can collapse the isolation.

Monitor for attempts to cross boundaries. Process access events, ptrace calls, and unusual handle requests are signals that something is probing isolation.

## Isolation Checklist

When assessing a workload, walk through these questions in order.

- Does the CPU enforce a clear boundary between user mode and kernel mode?
- Does each process have a private address space that the memory management unit enforces?
- Are all privileged operations routed through system calls with access checks?
- Does the workload run under the least powerful identity that can do its job?
- Is a mandatory policy present to limit what a compromised privileged process can do?
- Are namespaces and cgroups configured with restrictive settings?
- Are audit events collected from the layers that can deny access?

A yes answer to all seven questions describes a well-isolated workload. A no answer identifies a layer to investigate. This checklist is a thinking tool, not a compliance standard.

## Connecting Isolation to Monitoring

Isolation and monitoring are complementary. Isolation prevents an action; monitoring records attempts and successes. A defender who understands the layers can place sensors where they matter most. Process creation events sit at the sandbox boundary. Memory and thread events sit at the address-space boundary. File and registry events sit at the credential boundary. Audit denials sit at the mandatory-policy boundary.

When an incident occurs, ask which boundary the attacker crossed first. That question focuses the investigation and prevents time wasted on layers that held firm. It also guides hardening: strengthen the layer that failed rather than adding a new product at a layer that was never breached.

## Summary

Process isolation is a stack of layers: CPU privilege modes, virtual memory, system-call mediation, credentials, mandatory policy, and optional sandboxes. Each layer can deny an access independently, which provides defence in depth. Isolation protects memory, files, kernel state, and resources. User accounts, integrity levels, namespaces, and cgroups create boundaries at different scopes. Verify isolation by inspecting memory maps and system calls in a lab. Failures include memory corruption, driver flaws, broad handles, sandbox misconfiguration, and side channels.

## References

- [Linux kernel documentation: memory management](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Process Security and Access Rights (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights) — Microsoft. Accessed 2026-11-25.
- [Mandatory Integrity Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: namespaces](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Kernel page-table isolation — Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SC-2 and SC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
