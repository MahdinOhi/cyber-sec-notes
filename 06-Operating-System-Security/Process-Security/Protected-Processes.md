---
title: Protected Processes in Windows
aliases:
  - Protected Processes
tags:
  - operating-system-security
  - process-security
  - windows-internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Protected Processes in Windows

> [!info]+ Key idea
>
> A protected process is a Windows mechanism that restricts even privileged processes from reading or modifying it. It protects security software and media paths by raising a boundary above ordinary administrator rights.

## Introduction

Normally, a process running with administrator rights can open almost any other process on the machine, read its memory, and terminate it. That is a problem for security agents: malware that gains administrative rights can disable the very tool meant to stop it. Windows Protected Process Light, abbreviated PPL, creates a boundary that survives even administrative compromise.

A protected process carries a protection level stored in kernel state. When another process opens a handle to it, the kernel compares protection levels and types. Requests that would be allowed by the security descriptor can still be denied because of protection. Ordinary user code cannot remove the protection.

Protected processes first appeared for media playback to enforce digital rights management. Windows 8.1 introduced PPL, which extended the idea to a wider set of signers and levels. Security products now use PPL to protect anti-malware services, and technologies such as Credential Guard rely on protected processes to isolate secrets.

This note explains protection levels and types, how the kernel enforces them, how to inspect protection state, and what protection does not cover. Related notes cover [[Process-Permissions]] and [[Windows-Access-Tokens-Process]].

## Protection Levels and Types

Protection has two parts: a type and a level.

The type identifies the signer category. Common types include:

- None for ordinary processes.
- Authenticode for protected media processes.
- Windows for components signed by Microsoft.
- WinTcb for the highest trusted Windows components.
- Antimalware for registered anti-malware products.
- Lsa for the Local Security Authority process.

The level is a numeric value such as 0 for none, 1 for protected, 2 for light, 3 for enhanced, and 4 for maximum. Higher values are stronger.

The rule for access is roughly this: a process may open another protected process for powerful access only if its own protection type and level are equal or higher in the ordering, with some special cases between signer types. An ordinary process has no protection, so it cannot obtain broad access to a protected target. Even an administrator without protection is blocked.

> [!note]+
>
> PPL is stronger than integrity level but weaker than a hypervisor boundary. It protects against other processes, not against a compromised kernel.

## What Protection Blocks

Protection affects handle access rights. A caller may still open a protected process with limited rights such as `PROCESS_QUERY_LIMITED_INFORMATION`, which allows reading basic information like the process name and identifier. This is why Task Manager can list protected processes.

Operations that are typically blocked for unprotected callers include:

- Reading or writing the process memory.
- Creating a thread in the process.
- Suspending or terminating the process.
- Injecting a DLL.
- Replacing the process token.
- Modifying the process's security descriptor.

These are exactly the operations an attacker needs for process injection and for disabling an agent. This is why PPL is a strong defence against tampering. See [[Process-Injection-Concepts]] for the techniques that protection blocks.

## How the Kernel Enforces Protection

The kernel stores protection information in the process object. When a process calls `OpenProcess`, the object manager performs the usual access check against the security descriptor, then the protection check. If either fails, no handle is returned.

The protection check is separate from mandatory integrity control. Integrity levels compare labels; protection compares signer type and level. Both can deny the same request. A low-integrity process cannot write to a high-integrity object, and an unprotected process cannot obtain powerful access to a protected process.

A protected process must be signed by an allowed signer. The kernel verifies the signature when the image is loaded. This means protection depends on code signing and on the trust configuration of the machine. A custom or unsigned binary cannot become a protected process through ordinary APIs.

## The Protection Check Diagram

```mermaid
flowchart TD
    A["Caller requests handle"] --> B["Standard DACL check"]
    B --> C["Mandatory integrity check"]
    C --> D["Protection level check"]
    D --> E["Protection allows"]
    D --> F["Protection denies"]
    E --> G["Handle returned with rights"]
    F --> H["Access denied"]
    G --> I["Later operations limited by rights"]
```

The diagram shows three sequential gates. Passing the DACL is not enough. This layered design is why PPL resists an attacker who has administrative rights but no protection.

## Inspecting Protection State

PowerShell does not expose protection directly. Sysinternals Process Explorer shows a protection column for processes. In a lab virtual machine, run Process Explorer and add the Protection column through the column selector. Protected processes such as `LsaIso.exe` or the anti-malware service may show values such as `Antimalware` or `WinTcb`.

A lighter check is to attempt to open a protected process with broad rights from an unelevated context:

```powershell
Get-Process -Name MsMpEng -ErrorAction SilentlyContinue |
    Select-Object Id, ProcessName, Path
```

`MsMpEng.exe` is the Microsoft Defender antimalware service on many systems. The expected output shows its identifier and path if present. Attempting a memory read would require native interop and is not appropriate here. The point of the command is to locate a candidate protected process for observation, not to attack it.

For a documented view of protection, consult Microsoft's documentation and use tools designed for legitimate inspection. Do not attempt to bypass protection, even in a lab, unless the purpose is authorised security research on a machine you own and the steps are contained.

## Security Analysis

What protection defends against. PPL blocks process tampering from user-mode code, including code running as administrator. This covers a large class of real attacks where malware disables security agents before acting.

What protection does not defend against. It does not stop a vulnerable kernel driver from modifying memory, because drivers run in kernel mode. It does not stop a malicious administrator from loading a malicious driver if driver signing is not enforced. It does not stop logic flaws inside the protected program itself. It is not a replacement for behavioural detection.

Protected Process Light versus full protected process. Full protection, introduced earlier, was restrictive and limited to specific media scenarios. PPL is more flexible and supports multiple signer types. Most modern uses are PPL.

Effect on incident response. Investigators may be unable to dump the memory of a protected process using standard tools. This is intentional. Forensics teams use specialised, signed tooling provided by the vendor or collect telemetry through supported interfaces.

> [!warning]+
>
> Do not attempt to inject into, terminate, or dump a protected process on any production system. Even authorised tests should use a disposable lab and documented tooling.

## Common Mistakes and Misconceptions

A protected process is not invulnerable. It is protected from other processes. Kernel compromise bypasses it.

Integrity level and protection are different. A process can have high integrity without protection. Protection adds an extra check that even high-integrity callers must satisfy.

Being signed is not enough. The signer must match an allowed type and the image must load correctly. A self-signed binary does not gain protection.

## Advanced Perspective

Credential Guard uses virtualization-based security to isolate the Local Security Authority. The LSA process runs in a protected virtual trust level that the normal kernel cannot read. PPL is one part of the stack, but the stronger boundary comes from the hypervisor. This is an example of pushing isolation below the operating system kernel.

Hypervisor-enforced code integrity protects kernel memory from modification by drivers. It relies on virtualization-based security and is a separate feature from PPL. Together they raise the cost of kernel-level tampering substantially.

Application control products can register as protected anti-malware providers. Registration requires signing and a policy decision by Microsoft. This prevents arbitrary software from claiming protection and using it as a shield.

Research on protected processes focuses on the boundary between user-mode protection and kernel-mode trust. Driver signing requirements and hypervisor-enforced code integrity close the obvious paths. Attackers look for signed drivers with vulnerabilities, which is why driver inventory and blocklists are part of modern hardening.

## Historical Background

Protected processes were introduced in Windows Vista for a specific reason: high-value media content needed protection from copying by processes running as the same user. The kernel gained a protection field that restricted handle access, and only specially signed media applications could set it. The feature was narrow but proved that the kernel could enforce a boundary above ordinary access control.

Windows 8.1 introduced Protected Process Light. The "light" designation reflected a more flexible model with several signer types and levels. Microsoft could now allow anti-malware products that met signing requirements to protect themselves. This change was driven by real attacks in which malware with administrative rights terminated security agents.

Later versions added more signer types, including one for the Local Security Authority, and combined PPL with virtualization-based security. Credential Guard moved LSA secrets into an isolated environment that even the kernel cannot read. The trend is clear: sensitive processes are moved into progressively stronger boundaries as attackers gain more powerful primitives.

## Common Mistakes and Misconceptions

Protection does not make a process immune to compromise. A vulnerability inside the protected process still works. PPL protects against outside interference, not against bad input reaching the application.

A protected process is not the same as an elevated process. Elevation changes the token; protection changes the rules for opening the process. A process can have one without the other.

Standard administrative tools can still see basic information about protected processes. Limited query rights remain available so that task managers and monitoring tools work. The absence of full details in a listing does not mean the process is hidden.

Protection is not configurable by ordinary policy. It is set by the kernel based on signing and system configuration. An administrator cannot simply mark a custom program as protected.

> [!note]+
>
> PPL defends against user-mode tampering. Kernel-mode compromise is a different problem addressed by driver signing and hypervisor-enforced code integrity.

## Additional Lab Exercises

In an isolated Windows virtual machine, complete these exercises. First, run Process Explorer and add the Protection column. Identify processes with values such as WinTcb, Antimalware, or Lsa and record which are protected. Compare with ordinary processes showing None.

Second, use `Get-Process` to locate a protected candidate such as the antimalware service and note its identifier and path. Confirm that basic information is readable, which demonstrates that limited query access still works.

Third, read Microsoft's documentation on protected processes and compare the signer types with what you observed. Do not attempt to open protected processes with broad rights or to bypass protection. Clean up by closing the tools.

## Defensive Checklist

- Keep Microsoft Defender or another registered anti-malware product in protected mode.
- Enable driver signing and hypervisor-enforced code integrity where hardware permits.
- Monitor for unsigned drivers and unusual driver loads.
- Use supported telemetry interfaces rather than memory dumps for protected processes.
- Understand that PPL is one layer, not a replacement for behavioural detection.

## Comparison with Linux Protections

Linux has no exact equivalent of Protected Process Light. The closest combination is a set of independent mechanisms. The dumpable flag and ptrace scope restrict memory access between processes. Capabilities can remove powerful rights from a process. Security modules such as SELinux can deny access even to root. Seccomp limits the system calls available. User namespaces can run a service as root inside a boundary while remaining unprivileged on the host.

These layers achieve a similar goal through different means. PPL is a single property checked by the kernel at handle-open time. Linux spreads the equivalent protection across several checks. Neither approach is strictly stronger; each depends on configuration.

A practical difference is visibility. Windows deliberately limits what an administrator can learn about a protected process. Linux generally allows an administrator to inspect everything, which is useful for debugging but weaker against a compromised root account. Hardened Linux systems compensate with mandatory access control and audit logging.

## Troubleshooting Protected Process Observations

When a tool cannot read a process's memory, check the protection level before assuming a permissions bug. A denial from protection is expected for antimalware and credential components. Use supported telemetry instead of memory inspection.

When a security agent is unexpectedly terminable, check whether its protection is active. Some products disable protection in development builds or when a configuration flag is set. Verify with Process Explorer in a lab.

When documentation describes a process as protected but no column shows it, the version of Windows or the signer type may differ. Protection types are added over time, and older tools may not display newer values.

## Key Takeaways

Protection is a property of the process object, not of the user account or the executable name. The kernel checks it when a handle is opened, so later operations are constrained by what the handle was allowed to carry.

The layering matters. A request must pass the discretionary check, the integrity check, and the protection check. Understanding which layer denied a request is the first step in diagnosing an access problem.

PPL is a defence against user-mode tampering. It is not a defence against kernel compromise, and it does not fix vulnerabilities inside the protected program. Treat it as one layer in a broader endpoint strategy.

For incident response, use supported telemetry interfaces. Attempts to dump protected process memory with generic tools will fail by design, and that failure is a feature.

## Defensive Checklist

- Keep anti-malware protection enabled and verified in a lab.
- Enable hypervisor-enforced code integrity where hardware supports it.
- Require signed drivers and review new driver loads.
- Monitor for attempts to open protected processes with broad rights.
- Use supported telemetry interfaces for investigation.
- Treat protection as one layer alongside behavioural detection.

These steps preserve the boundary that PPL creates and ensure that a failure elsewhere does not collapse it.

## Summary

Protected Process Light raises a boundary above ordinary administrator rights by storing a signer type and protection level in the process object. The kernel checks protection after the DACL and integrity checks, blocking memory access, injection, suspension, and termination. Legitimate tools can still query limited information. PPL protects security agents and credential components from user-mode tampering but not from kernel compromise. Inspect protection with Process Explorer in a lab, and never attempt to bypass it on a production system.

## References

- [Protected processes (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/protected-processes) — Microsoft. Accessed 2026-11-25.
- [Process Security and Access Rights — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights) — Microsoft. Accessed 2026-11-25.
- [Credential Guard — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — Microsoft. Accessed 2026-11-25.
- [Hypervisor-enforced code integrity — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/hardware-security/hypervisor-enforced-code-integrity) — Microsoft. Accessed 2026-11-25.
- [Process Explorer — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) — Microsoft. Accessed 2026-11-25.
- [Mandatory Integrity Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1562.001 Disable or Modify Tools](https://attack.mitre.org/techniques/T1562/001/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
