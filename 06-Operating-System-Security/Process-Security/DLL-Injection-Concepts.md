---
title: DLL Injection Concepts for Defenders
aliases:
  - DLL Injection Concepts
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DLL Injection Concepts for Defenders

> [!info]+ Key idea
>
> DLL injection makes a Windows process load a library it did not intend to use. This note explains the mechanism only as far as needed to detect it, then concentrates on loader telemetry, detection rules, and mitigation in isolated labs.

## Introduction and Scope

A dynamic-link library, abbreviated DLL, is a library that Windows loads into a process at runtime. Loading is normally controlled by the program's imports or by explicit calls in its code. DLL injection changes that: an outside process causes a target to load a library of the attacker's choosing.

The technique is used legitimately. Application frameworks inject libraries to add features to existing programs, and debugging tools inject helper modules. Attackers use it because the loaded library becomes part of a trusted process. It inherits the process's token, integrity level, and network reputation, and it may not create a new process that monitoring tools would log.

This note is defensive. It describes the steps at a conceptual level, identifies the telemetry each step produces, and explains detection and mitigation. It does not provide working injection code. All exercises use an isolated virtual machine and legitimate tools. See [[Process-Injection-Concepts]] for the general model and [[Process-Hollowing-Concepts]] for a related variant.

> [!warning]+
>
> Do not inject libraries into processes on production systems. Even in a lab, prefer vendor-provided test utilities over custom code. Take a snapshot before any experiment.

## How Loading Works Normally

Windows loads a DLL through the loader (the part of the operating system that maps libraries into a process). A program can trigger loading in several ways.

Static imports are listed in the executable's import table. The loader resolves them at process startup.

Delay-loaded imports are resolved when a function is first called.

Explicit loading happens when code calls `LoadLibrary` with a path. The loader maps the file, resolves its imports, and calls its initialisation routine.

The DLL's entry point, often called `DllMain`, runs when the library is attached to the process. This is where initialisation code executes. An injected library relies on this: as soon as the library is attached, its code runs inside the target.

The search order for a DLL name without a full path is a frequent security topic. Windows searches specific directories in a defined order. If an attacker can place a DLL in an earlier directory than the legitimate one, the program loads the attacker's copy. This is DLL search order hijacking, a related but distinct issue. Defenders should watch for libraries loaded from user-writable paths.

## Conceptual Injection Steps

At a high level, a typical DLL injection follows this pattern.

1. The source process obtains a handle to the target with memory write and thread creation rights.
2. Memory in the target is reserved and a path to the DLL is written there.
3. A new thread is created in the target with its start address set to `LoadLibrary`, and the written path is passed as the argument.
4. The loader maps the DLL and calls its entry point inside the target process.
5. The library's code now runs with the target's identity and privileges.

Each step has an observable counterpart. Step one produces a process access event. Step two produces a cross-process memory write. Step three produces a remote thread whose start address is a library function rather than code inside the target's own modules. Step four produces a module load event. Step five produces the behaviour of the injected library.

```mermaid
flowchart TD
    A["Source process"] --> B["Open target handle"]
    B --> C["Write DLL path into target memory"]
    C --> D["Create remote thread at loader function"]
    D --> E["Loader maps DLL in target"]
    E --> F["DLL entry point executes"]
    B --> G["Signal: process access"]
    C --> H["Signal: cross-process write"]
    D --> I["Signal: remote thread"]
    E --> J["Signal: module load"]
```

The diagram pairs each step with a detection opportunity. A defender with kernel telemetry can observe several of these signals. A defender with only process-creation logs will see none of them, which is why module-load and thread telemetry matter.

## Observable Telemetry

Sysmon is the primary source for Windows DLL injection signals.

Event identifier 10 records process access, including the source, target, and requested rights. A source opening a browser with memory write and thread creation rights is suspicious.

Event identifier 8 records the creation of a remote thread. The event includes the source and target process and the start address of the new thread. A start address that corresponds to `LoadLibrary` or a similar loader function is a strong indicator.

Event identifier 7 records image loads. It shows which DLLs were loaded by which process and from which path. A library loaded from a temporary directory or a user profile is unusual for a system process.

Windows Security event 4688 records process creation with command line when auditing is enabled. It will not show DLL loads, so it is complementary rather than sufficient.

Endpoint detection tools usually add module-load telemetry and memory protection changes. Some also compute hashes of loaded modules and compare them with a baseline.

> [!note]+
>
> A remote thread alone is a weak signal because debuggers and profilers create them. Combine it with an unusual module load or a suspicious handle request for a high-confidence rule.

## Detection Logic

A useful detection rule combines events in a short time window.

Look for a process access event that requests memory write and thread creation rights against a target, followed within seconds by a remote thread in that target, followed by a module load from an unusual path. The combination is much stronger than any single event.

Increase severity when the target is a security product, an authentication process, or a browser. Increase it when the source is a script interpreter or an office application. Decrease it when the source is a known developer tool and the machine is in a development network segment.

For search-order hijacking, look for a process loading a DLL from a directory writable by a standard user when the legitimate copy lives in a system directory. Compare paths against a baseline collected from a clean machine.

Behavioural detection adds a second layer. After injection, the target may open network connections it never opened before, or write files in new locations. Those changes can reveal a successful injection even when the early events were missed. See [[Suspicious-Process-Behavior]].

## Mitigation

Mitigation targets the prerequisites.

Restrict process handles. Request only the rights a program needs. Protect security agents with Protected Process Light so an attacker cannot obtain the rights required for injection. See [[Process-Permissions]] and [[Protected-Processes]].

Control DLL loading. Windows provides safe DLL search mode, which moves the current directory later in the search order. Set it through policy where possible. Use absolute paths when loading libraries in privileged programs. Validate the signature of any library loaded by a sensitive process.

Apply application control. Solutions such as Windows Defender Application Control can block unsigned or unapproved DLLs from loading. This is a strong control because it stops the payload regardless of how injection was achieved.

Reduce privilege. A target running with a restricted token offers less to the attacker even if injection succeeds. Service hardening and integrity levels help. See [[Windows-Access-Tokens-Process]].

Collect telemetry centrally. Forward Sysmon events to a log server quickly. An attacker who compromises the host may clear local logs but cannot easily erase records already forwarded.

## Safe Lab Exercise

In an isolated Windows virtual machine, use Process Explorer to inspect the loaded modules of a harmless application such as Notepad. Record the paths of the DLLs and note that they come from system directories. Then enable Sysmon image-load logging for that process using a documented test configuration and observe event identifier 7 when the application starts. Do not inject anything.

Compare the observed event fields with the conceptual steps above. Identify which steps are visible without injection and which would require a remote thread event. Clean up by removing any test configuration.

## Common Mistakes and Misconceptions

DLL injection is not the same as DLL search order hijacking. Injection pushes a library into a running process; hijacking tricks a program into loading the wrong library during normal startup. Both produce suspicious module loads but the preceding events differ.

A trusted process name does not guarantee trusted code. After injection, the process identity remains the same while the code inside it changes. Verify module paths and hashes when investigating.

Not every unusual DLL load is malicious. Plugins and extensions load libraries from user directories by design. Baseline the environment before treating a path as suspicious.

## Advanced Perspective

DLL injection variants differ in how execution is triggered. Some create a remote thread at the loader function. Others modify an existing thread's context. Some rely on a registry setting that causes a library to load into many processes at startup. Each variant produces a different event pattern, which is why detection products maintain multiple rules.

Kernel-mode telemetry is harder to evade than user-mode hooks. A driver that observes thread creation and image loading sees the operation regardless of how user code called it. Attackers respond by using only built-in operating system features, a pattern often called living off the land. Defenders respond with behavioural analytics that look at what the process did after the injection.

Research into loader telemetry focuses on detecting a module whose hash does not match a known good version, or whose path is writable by an unprivileged user. These checks are cheap and produce few false positives in well-managed environments.

## Comparison with Other Library-Loading Techniques

DLL injection is one of several ways unwanted code enters a process. Side-loading places a malicious DLL next to a legitimate executable so the normal search order finds it. Phantom DLL loading names a library that does not exist, expecting a fallback path. Registry-based injection uses a setting that causes a DLL to load into many processes. Each variant produces a module load, but the preceding events differ.

Side-loading is usually visible as a module loaded from a user-writable directory by a process whose legitimate modules come from system directories. Registry-based injection is visible as a registry change followed by module loads across many processes. Injection from another process is visible as handle and thread events before the module load.

The defender's task is to connect the module load to its cause. A module load by itself is ambiguous; a module load preceded by a suspicious handle request is not.

## Historical Background

Dynamic-link libraries were introduced to save memory and support modular software. The loader's ability to resolve names at runtime created a flexible extension mechanism, and software vendors used it for plugins. Attackers recognised the same flexibility as a way to run code inside another process.

Early injection tools relied on creating a remote thread at the loader function. Sysmon event 8 made that visible. Attackers moved to variants that loaded libraries through registry settings or through a parent process, avoiding remote thread events. Vendors added image-load logging, which is Sysmon event 7, and began comparing module hashes against baselines.

Modern application control products can block a DLL that is not approved, regardless of how loading was triggered. This is a more durable control than looking for a specific injection step, because it targets the payload rather than the delivery mechanism.

## Additional Lab Exercise

In an isolated Windows virtual machine, use Process Explorer to list the modules loaded by several processes. Identify which modules come from system directories and which come from user directories. Enable Sysmon image-load logging for one harmless process and record event identifier 7. Then create a harmless test library with a vendor-provided utility if one is available and observe how the event changes. Do not use custom injection tools. Remove test files and configurations afterwards.

## Key Takeaways

A DLL becomes code inside the target process, so it inherits all of the target's authority. This is why the technique is attractive and why module provenance matters.

The loader is a legitimate operating system feature. Detection must focus on abnormal context, such as an unusual path or a preceding handle event, rather than on the existence of loading itself.

Application control addresses the payload directly. Handle restrictions and protected processes address the delivery steps. Both are useful.

## Defensive Checklist

- Enable Sysmon image-load logging with a tested configuration.
- Record module paths and hashes for sensitive processes.
- Alert on modules loaded from user-writable directories by system processes.
- Collect process access events with requested rights.
- Correlate remote thread creation with subsequent module loads.
- Enable safe DLL search mode and use absolute paths in privileged code.
- Apply application control to block unapproved libraries.
- Baseline plugin behaviour so legitimate extensions are not flagged.

These steps cover both the delivery events and the payload, which makes detection resilient to changes in technique.

## Connecting Module Loads to Behaviour

A module load is a moment in time. The meaning comes from what happens next. A newly loaded library that starts a network connection, writes to a startup folder, or creates a child process is part of a larger action. A library loaded during normal application startup is usually routine.

Correlate module loads with process creation and network telemetry. If a process loads an unusual library and then connects to an unfamiliar destination, treat the pair as one event. If the same library appears across many machines in a short period, escalate the priority because that pattern suggests a campaign.

Maintain a list of legitimate libraries per application where feasible. A browser has a predictable set of plugin modules; a deviation is meaningful. This is more reliable than a global allow list because it accounts for the role of each process.

## Summary

DLL injection causes a Windows process to load a library of an attacker's choosing, hiding code inside a trusted process. Defenders observe process access, cross-process memory writes, remote threads, and module loads, with Sysmon events 10, 8, and 7 providing the core evidence. Combine events in a short window and add context about source and target. Mitigations include least-privilege handles, protected processes, safe search order, application control, and central telemetry. Study module loads with Process Explorer in a lab; do not run injection code on shared systems.

## References

- [MITRE ATT&CK: T1055.001 Dynamic-linker Injection](https://attack.mitre.org/techniques/T1055/001/) — MITRE. Accessed 2026-11-25.
- [Dynamic-link library injection (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-injection) — Microsoft. Accessed 2026-11-25.
- [Dynamic-link library search order — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Process Explorer — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) — Microsoft. Accessed 2026-11-25.
- [Windows Defender Application Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/) — Microsoft. Accessed 2026-11-25.
- [Process Security and Access Rights — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights) — Microsoft. Accessed 2026-11-25.
- [Protected processes — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/protected-processes) — Microsoft. Accessed 2026-11-25.
