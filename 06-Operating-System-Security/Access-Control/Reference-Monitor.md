---
title: Reference Monitor
aliases:
  - Reference Monitor
  - Security Kernel
tags:
  - operating-system-security
  - access-control
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Reference Monitor

> [!info]+ Key idea
>
> A reference monitor is the abstract machine that checks every subject's access to every object against the policy and cannot be bypassed. Operating systems implement it as the kernel's security checks, which must be complete, tamperproof, and simple enough to verify.

## Introduction and purpose

Access control is only as strong as the point where it is enforced. If a program can skip the check, the policy is worthless. The reference monitor is the idealised description of a component that never gets skipped. It sits between subjects and objects, mediates every access, and cannot be modified by untrusted code.

The concept comes from a 1970s study for the United States government and remains the central design principle of secure operating systems. No real system implements it perfectly, but the closer a design comes, the stronger its security boundary. Linux and Windows both build their access checks around this idea, using kernel mode and privileged execution to make the check unavoidable.

> [!note]+ Abstract versus concrete
>
> The reference monitor is a model. The security kernel is the part of an operating system that implements the model. The trusted computing base is everything that must be trusted for the policy to hold. These terms are related but not interchangeable. See the advanced section below.

## Depth level 1: fundamentals

### The three required properties

A valid reference monitor has three properties.

1. Complete mediation: every access to every object passes through it. There is no back door.
2. Tamperproof: untrusted subjects cannot change it or its policy data.
3. Small enough to be verified: its code is simple enough that correctness can be checked, ideally by formal methods.

### Why kernel mode matters

Modern CPUs provide at least two privilege levels: user mode for applications and kernel mode (also called privileged or supervisor mode) for the operating system. User programs cannot read kernel memory or execute privileged instructions. By placing the reference monitor in kernel mode, the system ensures that a user program cannot reach around it. Memory protection hardware enforces this boundary. See `04-Memory-Protection/` in this vault.

### A simple analogy

Think of a secure building with one guarded entrance. Every person must pass the guard, the guard cannot be bribed or replaced by a visitor, and the rules the guard follows are short and clear. If there is a second unguarded door, complete mediation fails. If a visitor can rewrite the rulebook, tamperproofness fails. If the rulebook is thousands of pages of contradictions, verification fails.

## Depth level 2: technical internals

### Linux implementation

Linux does not have one single reference monitor object, but the system call boundary plus kernel access checks play that role. When a process requests a file operation, the kernel traps from user mode to kernel mode, resolves the object, and runs permission checks. The Linux Security Modules framework (LSM) adds hooks at security-critical points so that mandatory modules such as SELinux or AppArmor can add their own decisions. The hooks are called inside the kernel, so a process cannot skip them. See [[SELinux-Architecture]] and [[AppArmor-Architecture]].

The kernel also uses capabilities for actions that are not object-based. A process must hold the relevant capability in its credentials to perform actions such as loading a kernel module or changing the system time. See [[Linux-Capabilities]].

### Windows implementation

Windows uses a component often called the Security Reference Monitor, part of the NT executive. It performs access checks on objects using the caller's token and the object's security descriptor. The object manager routes requests through the monitor before returning a handle. Kernel mode protects the monitor and its data structures from user processes. See [[Windows-Access-Tokens]] and [[Security-Descriptors]].

### The mediation flow

```mermaid
flowchart TD
    A["User mode request"] --> B["System call or native API enters kernel mode"]
    B --> C["Kernel identifies subject and object"]
    C --> D["Reference monitor consults policy"]
    D --> E{"Policy allows operation"}
    E -->|No| F["Deny and write audit event"]
    E -->|Yes| G["Perform operation inside kernel"]
    G --> H["Return result to user mode"]
    F --> H
```

The key boundary is between user mode and kernel mode. A user program cannot construct its own path directly to the object because hardware prevents it from addressing kernel memory or issuing privileged instructions. Every route converges on the system call entry point.

### Complete mediation and file descriptors

One subtle issue is that a check performed once must remain valid. Linux returns a file descriptor after an open check; later reads use the descriptor, not the path name. Windows returns a handle with an access mask. In both cases the granted right travels with the reference, so a later operation cannot silently target a different object. This closes the time-of-check to time-of-use gap. See [[Complete-Mediation]].

## Depth level 3: security analysis

### Bypass through missing hooks

A reference monitor is only complete if every relevant operation has a hook. When a kernel feature is added without a corresponding security check, a bypass appears. This has happened with new system calls, new file system features, and kernel interfaces. The defensive practice is to audit all paths that reach an object and to require security review for new kernel entry points.

### Tampering through kernel compromise

If an attacker gains kernel-mode execution, the monitor can be disabled. This is why kernel exploit mitigation matters so much. Drivers are a common weak point because they run in kernel mode and may be written with fewer safeguards. Signed drivers and driver isolation reduce this risk. See `06-Windows-Security/` for driver signing details.

### Covert channels

A reference monitor controls overt access, but a subject may leak information through side effects such as timing, cache state, or resource usage. These are covert channels and are outside the basic model. High-assurance systems analyse them separately, often with significant cost and restrictions on sharing.

### Verification

The third property is the hardest. A large kernel cannot be fully verified with current techniques. Systems respond by keeping the security-critical core small, using formal methods on that core, and testing the rest. Microkernel designs try to minimise the trusted code. Research projects have produced formally verified kernels, but they are not yet mainstream.

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. These commands inspect which enforcement components are active.

### Inspecting Linux enforcement

```bash
# List active Linux Security Modules
cat /sys/kernel/security/lsm

# Show the current SELinux enforcement state
getenforce 2>/dev/null || echo "SELinux tool not installed"

# List loaded kernel modules that affect security
lsmod | grep -E 'selinux|apparmor|capability'
```

- `cat /sys/kernel/security/lsm` reads the kernel's list of active security modules. The output is a comma-separated list such as `capability,file,seccomp,selinux`. The order reflects hook call order.
- `getenforce` prints the SELinux mode: Enforcing, Permissive, or Disabled. The `2>/dev/null` hides errors if the tool is absent, and `|| echo` prints a fallback message.
- `lsmod` lists loaded kernel modules. The `grep -E` filter uses a regular expression to show only security-related names.

Expected output depends on the distribution. Ubuntu commonly shows AppArmor; Fedora and RHEL commonly show SELinux. No special rights are needed to read these files. See [[SELinux-Architecture]] and [[AppArmor-Architecture]].

### Inspecting Windows enforcement

```powershell
# Show the current integrity level and privileges
whoami /groups | Select-String -Pattern 'Mandatory Level|Integrity'

# List the security descriptor of a protected system object
Get-Acl -Path C:\Windows | Select-Object -ExpandProperty Access | Select-Object -First 5
```

- `whoami /groups` lists groups and the mandatory level in the token. `Select-String` filters lines containing the words Mandatory Level or Integrity.
- `Get-Acl -Path C:\Windows` reads the security descriptor of that directory. `Select-Object -ExpandProperty Access` lists entries and `Select-Object -First 5` limits the display to five lines.

Expected output includes a line such as `S-1-16-8192` representing a medium integrity level. Reading your own token needs no elevation. See [[Windows-Integrity-Levels]].

## Depth level 5: advanced topics

### Security kernel and trusted computing base

The security kernel is the collection of hardware and software that implements the reference monitor. The trusted computing base (TCB) is the set of all components that must be trusted for the security policy to hold. If any part of the TCB is flawed, the policy can be defeated. A design goal is to keep the TCB small. This is one reason that a small hypervisor can be more trustworthy than a large general-purpose operating system.

### Formal verification

High-assurance projects use mathematical proofs to show that a kernel enforces its policy. Tools such as proof assistants verify that code matches a specification. The result is strong evidence, though it depends on the correctness of the specification and the compiler. Formal verification is costly and is used mainly in defence and safety-critical systems.

### Hardware assistance

Hardware provides the foundation. Privilege rings or exception levels isolate kernel code. The memory management unit enforces read and write permissions on pages. Some processors add features such as trusted execution environments that isolate sensitive code from the main operating system. These mechanisms make the monitor tamperproof against user code. See `02-Boot-Security/` and `04-Memory-Protection/` in this vault.

### The ideal and the real

No mainstream operating system fully satisfies all three properties. Kernels are large, drivers introduce trusted code, and new features sometimes add unchecked paths. The reference monitor remains valuable as a standard to measure against. When you review a design, ask where the monitor is, whether every path reaches it, and what would happen if an attacker could modify it.

## Comparison of implementations

| Aspect | Linux | Windows |
|---|---|---|
| Mediation point | System call boundary and LSM hooks | Native API and Security Reference Monitor |
| Subject data | Process credentials and capabilities | Access token with SIDs and privileges |
| Object data | Inode metadata and security labels | Security descriptor with DACL and SACL |
| Mandatory layer | SELinux or AppArmor hooks | Mandatory integrity control |
| Protection | User and kernel modes, memory protection | User and kernel modes, memory protection |
| Weak point | Unchecked kernel paths and drivers | Unchecked kernel paths and drivers |

## The monitor in the system call path

To see complete mediation in practice, follow a single request from start to finish. Suppose a program wants to read a file.

1. The program calls a library function such as `open`. The library places the system call number and arguments in the expected registers or stack positions.
2. A trap instruction transfers control to kernel mode. Hardware saves the user context and switches to the kernel stack. The program cannot influence which kernel code runs.
3. The kernel system call dispatcher validates the arguments and resolves the path to an object. This step also checks that pointers passed from user space refer to user memory, not kernel memory.
4. The permission check runs. On Linux, generic permission code and any loaded security modules evaluate the request. On Windows, the security reference monitor compares the token with the security descriptor.
5. If the check passes, the kernel performs the operation and creates a file descriptor or handle with the granted rights. If it fails, an error status is prepared.
6. The kernel returns to user mode with a result. The audit record, if required, has already been emitted.

Every step after the trap happens in code the user cannot modify. That is what makes the check tamperproof in practice. The one assumption is that the kernel itself is correct and uncompromised.

### Where new features create gaps

The path above is well understood for normal files. Problems appear when a kernel subsystem offers a new way to reach an object without using the standard path. Examples include special file systems, direct device interfaces, and kernel APIs exposed to user programs. Security reviewers treat every new system call as a candidate bypass and require that it invoke the same checks. This is why kernel development guidelines emphasise reusing existing permission helpers.

## Historical development

The reference monitor was described in a 1972 study led by James Anderson. The study argued that secure systems need a single, verifiable control point. The idea influenced the design of the security kernel and the trusted computing base. In the 1980s, projects such as the Kernel Secure Kernel and later SELinux explored how to build systems close to the ideal. The Orange Book, a United States government standard, used the concept to define assurance levels. Although that standard is retired, its vocabulary survives in security engineering.

The practical lesson from this history is that assurance and features compete. A small kernel is easier to verify but offers fewer services. A large general-purpose kernel is feature rich but hard to prove correct. Modern systems accept the tradeoff and place critical checks in a small, well-reviewed subset of the kernel.

## Comparison with related designs

| Design | Focus | How it relates to the monitor |
|---|---|---|
| Security kernel | Implements the monitor in software and hardware | Is the concrete realisation of the model |
| Trusted computing base | All trusted components | Must include the monitor and its policy data |
| Reference validation mechanism | Alternative name from early literature | Same idea, emphasises validation |
| Complete mediation | Property that every access is checked | One of the three required properties |
| Security model | Abstract policy, such as Bell-LaPadula | Describes what the monitor should enforce |

A common error is to treat the model and the policy as the same thing. The reference monitor enforces whatever policy it is given. If the policy is wrong, a perfect monitor enforces the wrong rule. This is why policy review matters as much as mechanism review. See [[Permissions-and-Policies]].

## Common mistakes and misconceptions

- Believing the reference monitor is a single program you can list with a command. It is a model realised across the kernel.
- Assuming a check in user space counts as complete mediation. It can be bypassed.
- Forgetting that kernel-level compromise defeats the monitor.
- Confusing the monitor with the policy it enforces.

## Summary

The reference monitor is the ideal of a complete, tamperproof, verifiable access check. Linux implements the idea through the system call boundary and LSM hooks; Windows through the Security Reference Monitor and the object manager. Kernel mode protects the check. The model remains the standard against which real systems are judged.


## Scenario review

The ideal of a complete, tamperproof check is a standard to measure against, not a file to find.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A new kernel feature reaches an object without a check; describe the failure.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user program tries to modify the monitor; explain why hardware stops it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A system is large and hard to verify; describe the security kernel approach.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Anderson, J. P. — Computer Security Technology Planning Study (1972)](https://csrc.nist.gov/publications/detail/conference-paper/1972/10/01/computer-security-technology-planning-study) — NIST. Accessed 2026-11-25.
- [Linux Security Modules documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Security Reference Monitor](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/securing-windows-drivers) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Complete-Mediation]] and [[Access-Control-Fundamentals]].
