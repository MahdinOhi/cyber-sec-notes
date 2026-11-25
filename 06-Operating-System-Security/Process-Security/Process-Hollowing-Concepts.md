---
title: Process Hollowing Concepts for Defenders
aliases:
  - Process Hollowing Concepts
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Hollowing Concepts for Defenders

> [!info]+ Key idea
>
> Process hollowing starts a legitimate process in a suspended state, replaces its code with different code, and then resumes it. The result looks like a trusted program while running something else. This note explains only enough mechanism to detect that, with detection and mitigation as the focus.

## Introduction and Scope

Process hollowing is a variant of process injection with a distinctive property: the process image itself is replaced. An attacker starts a legitimate program in a suspended state, so its threads do not execute yet. The original code is removed from memory and a different executable is mapped in its place. The process is then resumed.

To an observer looking at a process list, the program appears to be the legitimate one. Its name, path, and parent are correct. Its memory, however, contains different code. This makes hollowing harder to detect than simple injection, because the misleading identity is established at creation time.

This note is written for defenders. It describes the conceptual steps, the telemetry that reveals them, detection rules, and mitigations. It does not provide working code. All exercises use an isolated virtual machine and legitimate inspection tools. See [[Process-Injection-Concepts]] and [[DLL-Injection-Concepts]] for related variants.

> [!warning]+
>
> Do not perform process hollowing on production systems. Use an authorised lab with a snapshot, and prefer observing vendor test utilities to writing your own tools.

## Conceptual Steps

The technique has three phases.

Phase one is suspended creation. A process is created with a flag that suspends its primary thread before any user code runs. On Windows this is the `CREATE_SUSPENDED` flag. The process object exists, its image is mapped, and its identifier is assigned, but its thread is paused.

Phase two is image replacement. The original executable memory is unmapped or overwritten, and a different executable image is mapped into the same address space. The entry point is changed so that execution begins in the new code. The process identifier and token remain unchanged.

Phase three is resumption. The suspended thread is resumed and begins executing the replacement code. From this point, the operating system and monitoring tools still report the original program name and path.

Each phase is observable. Suspended creation appears as a process creation event with a suspended flag or as a short delay before activity. Image replacement appears as a mismatch between the process's reported path and the memory contents, or as a large executable memory region that does not match the file on disk. Resumption appears as a thread starting from an entry point that does not match the reported module.

```mermaid
flowchart TD
    A["Create process suspended"] --> B["Legitimate image mapped"]
    B --> C["Original code unmapped or overwritten"]
    C --> D["Replacement image mapped"]
    D --> E["Entry point redirected"]
    E --> F["Thread resumed"]
    F --> G["Reported name differs from running code"]
    B --> H["Signal: suspended creation"]
    C --> I["Signal: memory unmapping"]
    D --> J["Signal: image mismatch"]
    F --> K["Signal: unusual thread start"]
```

The diagram pairs each phase with a detection opportunity. The image mismatch is the most distinctive signal, because few legitimate programs rewrite their own executable image after startup.

## Why the Identity Is Misleading

On Windows, a process's identity in most listings comes from the executable path recorded at creation. Task Manager, `Get-Process`, and Sysmon event 1 all report that path. If the memory is later replaced, those tools still show the original path.

This is why hollowing defeats name-based trust. An analyst who sees `explorer.exe` or a signed system utility may assume it is benign. Verification requires comparing the in-memory image with the file on disk, or observing the events that occurred between creation and resumption.

The same idea applies on Linux in a different form. A process can call `execve` to replace its image, but that produces a new exec audit event with the new path. Attackers therefore prefer techniques that avoid exec or that manipulate the recorded command line. This is why exec auditing is a useful compensating control on Linux. See [[Fork-and-Exec-OS]] and [[Process-Masquerading]].

## Observable Telemetry

Windows sources:

Sysmon event identifier 1 records process creation. The event may show a suspicious parent-child pair or a known target of hollowing such as a system utility started from an unusual location.

Sysmon event identifier 8 records remote thread creation if a different process performs the operation. In hollowing, the thread may be created by the same process or by a parent, so this event may not always appear.

Endpoint tools with memory telemetry can detect a mismatch between the executable section in memory and the file on disk. They can also detect a process whose entry point lies outside the expected module. These are the strongest signals.

Windows Security auditing records process creation with command line. A suspicious command line, such as a system utility with no arguments launched from a user profile, raises suspicion even before memory analysis.

Linux sources:

Audit rules on `execve` record image changes. A process that starts as one program and execs another produces two records with different paths. Correlating them within a short window reveals the transition.

`/proc/<pid>/exe` is a symbolic link to the executable file. Comparing it with `/proc/<pid>/cmdline` and with memory maps can reveal inconsistency. See [[Linux-proc-Process]].

> [!note]+
>
> Memory-image verification needs specialised tooling. Interactive inspection in a lab is useful for learning, but production detection belongs in an endpoint agent with kernel visibility.

## Detection Logic

A practical Windows rule combines these conditions.

First, a process creation event for a commonly impersonated executable, such as a system utility that usually runs from a protected directory. Second, a short window with no normal activity followed by network connections or file writes inconsistent with that program's role. Third, a memory or module anomaly from endpoint telemetry.

Another rule looks for a process whose loaded modules do not include the module reported as its executable path. If a process claims to be a system utility but no module matching that path is mapped, the image was likely replaced.

A third rule focuses on suspended creation. A process created suspended and resumed after a delay by a process that is not a debugger is unusual. Correlate with handle access events to see whether another process opened it with memory-write rights.

Reduce false positives by allowing known debuggers, installers, and security tools. Some legitimate products start processes suspended to inspect them before allowing execution. Maintain an allow list based on observed behaviour.

## Mitigation

Mitigation reduces the attacker's ability to prepare a hollowed process or limits its value.

Restrict handle rights. Hollowing requires memory write and often thread creation access. Least-privilege handles and protected processes block these steps. See [[Process-Permissions]] and [[Protected-Processes]].

Enable exploit protections. Control flow guard and related features make redirected execution harder. These are part of the memory-protection chapter and complement process-level controls.

Apply application control. If an attacker cannot map arbitrary executable code, replacement fails. Windows Defender Application Control and equivalent products are strong controls.

Audit exec on Linux. Recording every `execve` with path and command line makes image transitions visible. Review transitions where a short-lived process changes program.

Collect memory telemetry. Endpoint agents with kernel access can verify in-memory images against disk. This is the most direct detection method and the hardest to evade.

Forward events centrally. An attacker who controls the host may clear local logs. Central collection preserves evidence of the creation and access events.

## Safe Lab Exercise

In an isolated Windows virtual machine, use Process Explorer to inspect a harmless process and note the columns that show the executable path, the image file, and the thread start addresses. Use the built-in properties dialog to view the process image path. Record what a defender would see if the name were misleading but the memory were different.

In an isolated Linux virtual machine, start a harmless process, exec a different harmless program from it, and observe the two audit records. Confirm that the path changed and the process identifier did not. Use `ps` and `/proc/<pid>/exe` to inspect the result. Clean up all test processes.

## Common Mistakes and Misconceptions

Hollowing is not the same as DLL injection. Injection adds a library to an existing image; hollowing replaces the image itself. The telemetry differs accordingly.

A process name is not proof of identity. This is the central lesson of hollowing. Always verify with a path, a hash, or a memory check.

Suspended creation is not automatically malicious. Debuggers and security products use it. Context matters: the parent process and the reason for suspension separate legitimate from suspicious cases.

## Advanced Perspective

Hollowing variants differ in how they replace the image and where they place the replacement code. Some map a full executable, others map only a small stub. Some keep the original module loaded to preserve its appearance. Each variant produces a different memory pattern, which is why vendors maintain multiple detection rules.

Kernel telemetry can detect the unmapping of the original executable section, an operation that few legitimate programs perform after startup. This signal is difficult for an attacker to avoid because the kernel must update page tables when memory is unmapped.

Research in this area focuses on reducing false positives from legitimate self-updating applications and just-in-time compilers. These programs create executable memory at runtime but normally do not replace their own primary image. That distinction gives detectors a useful boundary.

## Comparison with Related Techniques

Hollowing is often confused with injection and masquerading. The distinction is useful for detection engineering.

Injection into a running process leaves the original image intact and adds code. Hollowing replaces the original image, so the file on disk no longer matches memory. Masquerading changes only what the process is called, leaving both image and code consistent with a different identity.

The strongest telemetry therefore differs. Injection is best detected through handle and thread events. Hollowing is best detected through image mismatch. Masquerading is best detected through path and hash verification. A detection stack that covers all three is more resilient than one built around a single technique.

## Historical Background

Hollowing became widely documented in the 2010s as endpoint tools improved at logging process creation and remote threads. Attackers wanted a way to run code under a trusted process name without generating the module-load and remote-thread events that injection produced. Starting a legitimate process suspended and replacing its image achieved that.

Vendors responded with memory-image verification. Endpoint agents compare the executable section in memory with the file on disk and flag differences. This remains one of the most effective detections because few legitimate programs rewrite their own image after startup.

More recent variants use signed binaries as hosts and keep the original module loaded while running replacement code from a separate region. This reduces the image mismatch signal, which is why behavioural telemetry and parent-child analysis remain important.

## Additional Lab Exercise

In an isolated Windows virtual machine, use Process Explorer to examine a harmless process and record the executable path, module list, and thread start addresses. Use the properties dialog to see where the image comes from. Now start a second harmless process with the system's supported suspended-start mechanism and observe that the process appears in listings before it produces activity. Resume it and confirm normal behaviour. Record how the observable state differs between suspended and running states. Close the processes afterwards.

## Key Takeaways

The misleading identity in hollowing comes from creation, not from a later name change. The recorded path is accurate for the process that was started but inaccurate for the code that runs.

Image mismatch is the distinctive signal, but it requires memory visibility. Endpoint agents with kernel access provide it; simple event logs do not.

Combine creation context, handle access, and memory telemetry. Any one signal is ambiguous; together they are strong.

## Defensive Checklist

- Record process creation with path, hash, and command line.
- Note suspended creation and correlate it with the process that resumes the thread.
- Collect memory telemetry that compares in-memory images with files on disk.
- Alert on thread start addresses outside mapped modules.
- Watch for commonly impersonated executables launched from unusual directories.
- Combine creation context with post-creation behaviour such as new network connections.
- Apply application control and exploit protections to reduce success.
- Forward events centrally to preserve evidence of the earliest steps.

Hollowing is difficult to see with creation logs alone. The checklist adds the memory and behavioural layers that make it visible.

## Connecting Hollowing to Behaviour

Hollowing is a concealment step. The interesting activity happens after the process resumes. Analysts should look for a trusted process that suddenly behaves unlike itself: a system utility that opens a network socket, a browser helper that writes to a startup directory, or a signed application that spawns a command shell.

Collect a short history around the process creation. The parent that launched the suspended process is important, because a document viewer launching a system utility is a common pattern. The user context matters too; a service account starting an interactive utility is unusual.

Because hollowing can defeat name-based allow lists, behavioural baselines are especially valuable. Learn what each trusted program normally does on your systems, then alert on deviations. This approach catches hollowing even when memory telemetry is unavailable, though with less precision.

## Measuring Detection Coverage

A useful exercise is to ask which of the four signals in this note your environment actually collects. If process creation is logged but memory telemetry is absent, then image mismatch detection is unavailable and you must lean on creation context and behaviour. Knowing the gap is better than assuming coverage.

Next, test the signals with legitimate tools. A debugger starting a process suspended will produce the same first signal as hollowing. If your rules cannot distinguish that from a normal developer action, they will either generate noise or be disabled. Build an allow list based on observed behaviour before deployment.

Finally, verify that events reach a central store quickly. A detection that depends on local logs can be erased after the host is compromised. Central forwarding is part of the control, not an optional extra.

## Final Note on Scope

Study hollowing by observing suspended creation and image properties with legitimate tools. That gives the same detection lessons without producing attack capability. Keep all experiments inside a disposable lab.

## Summary

Process hollowing starts a trusted process suspended, replaces its image, and resumes it so the reported name differs from the code running. Observable signals are suspended creation, memory unmapping and remapping, image mismatch, and unusual thread start addresses. Combine process creation, handle access, and memory telemetry for high-confidence detection. Mitigations include least-privilege handles, protected processes, exploit protections, application control, and central event forwarding. Study the concept with Process Explorer and audit records in a lab, never with working attack code on shared systems.

## References

- [MITRE ATT&CK: T1055.012 Process Hollowing](https://attack.mitre.org/techniques/T1055/012/) — MITRE. Accessed 2026-11-25.
- [CreateProcessA function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessa) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Process Explorer — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) — Microsoft. Accessed 2026-11-25.
- [Windows Defender Application Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/) — Microsoft. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
