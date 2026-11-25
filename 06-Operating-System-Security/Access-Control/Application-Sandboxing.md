---
title: Application Sandboxing
aliases:
  - Application Sandboxing
  - Process Sandboxing
tags:
  - operating-system-security
  - access-control
  - advanced
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Application Sandboxing

> [!info]+ Key idea
>
> Application sandboxing confines a program to a small set of resources so that a compromise cannot reach the rest of the system. It combines access-control tools such as capabilities, tokens, integrity levels, and mandatory profiles into a boundary around untrusted code.

## Introduction and purpose

Modern software processes untrusted input: web pages, documents, images, and network data. A bug in such a program can give an attacker control of the process. Sandboxing limits what that compromised process can do. A browser tab cannot read your documents; a media decoder cannot open network sockets; a plugin cannot change system settings.

Sandboxing is not one technology. It is a design goal built from several mechanisms. On Linux it uses capabilities, seccomp, namespaces, and mandatory modules. On Windows it uses restricted tokens, integrity levels, AppContainer, and job objects. The common idea is least authority applied to a process. See [[Least-Privilege]] and [[Capability-Based-Access-Control]].

> [!note]+ Sandbox versus virtual machine
>
> A virtual machine emulates a whole computer and is a strong boundary. A sandbox confines a process inside the same operating system and is lighter but relies on the kernel being correct. See `05-Process-Security/` in this vault for isolation details.

## Depth level 1: fundamentals

### The trust boundary

A sandbox defines a boundary between untrusted code and the rest of the system. Everything the code needs crosses the boundary through a narrow interface, often a broker process that checks requests. The smaller the interface, the stronger the sandbox.

### What a sandbox restricts

Common restrictions include which files may be read or written, which capabilities or privileges are available, which system calls may be used, which network endpoints are reachable, and which processes may be contacted. Memory isolation from the operating system is provided by hardware and the kernel. See `04-Memory-Protection/` in this vault.

### Brokers and privileges

A sandboxed worker usually has minimal rights. When it needs a privileged action, such as saving a downloaded file, it asks a broker process. The broker validates the request and performs the action. This is the reference monitor pattern applied inside an application. See [[Reference-Monitor]].

## Depth level 2: technical internals

### Linux building blocks

Linux sandboxes commonly use several kernel features. Capabilities remove broad root rights. Namespaces give a private view of processes, mounts, and network resources. Seccomp filters the system calls a process may make. Control groups limit resource use. Mandatory modules such as SELinux or AppArmor constrain file and network access. See [[Linux-Capabilities]] and [[AppArmor-Architecture]].

### Windows building blocks

Windows sandboxes use restricted tokens, which add restricting SIDs that must also satisfy the DACL. Integrity levels block writes up. AppContainer tokens carry capability SIDs that grant specific resources. Job objects limit processes and resources. See [[Windows-Access-Tokens]] and [[Windows-Integrity-Levels]].

```mermaid
flowchart TD
    A["Untrusted process starts"] --> B["Apply restricted token or reduced capabilities"]
    B --> C["Set integrity level or mandatory profile"]
    C --> D["Limit system calls and namespaces"]
    D --> E["Route privileged requests through broker"]
    E --> F{"Broker validates request"}
    F -->|No| G["Deny"]
    F -->|Yes| H["Perform action on behalf of worker"]
```

The diagram shows that several layers apply at startup and that privileged work goes through a validator. No single layer is trusted alone.

## Depth level 3: security analysis

### Escaping the sandbox

An escape happens when untrusted code reaches a resource outside the boundary. Causes include a bug in the broker, an over broad rule, or a kernel flaw. Researchers frequently demonstrate escapes through buggy brokers. The defence is a small, reviewed broker interface and layered kernel restrictions. See [[Privilege-Escalation-AC]].

### Overly broad rules

A sandbox that allows too much is little better than none. Examples include a profile that grants write access to a whole home directory or a token that includes powerful groups. Review the effective rights of the sandboxed process, not only the intended design. See [[Least-Privilege]].

### Confused deputy in brokers

A broker that performs actions without checking the worker's request becomes a confused deputy. The worker can ask it to open an arbitrary file. The broker must validate paths, destinations, and operations against a policy. See [[Subjects-and-Objects]].

### Detection

Monitor process creation, token changes, and attempts to access resources outside a sandbox profile. Denials from mandatory modules are useful signals. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use isolated labs. The following commands inspect sandbox related state rather than creating exploits.

### Inspecting Linux sandbox controls

```bash
# Show capabilities of the current process
getpcaps $$

# Show seccomp mode from process status
grep '^Seccomp' /proc/$$/status

# Show active security modules
cat /sys/kernel/security/lsm
```

- `getpcaps $$` prints capability sets.
- `grep '^Seccomp' /proc/$$/status` prints a number describing seccomp mode: 0 disabled, 1 strict, 2 filter.
- `cat /sys/kernel/security/lsm` lists active modules.

Expected output is a capability list, a seccomp number, and a module list. No special rights are needed for your own process. See [[Linux-Capabilities]].

### Inspecting Windows sandbox controls

```powershell
# Show token privileges and groups relevant to sandboxing
whoami /priv
whoami /groups | Select-String -Pattern 'Mandatory Level|AppContainer|Capability'

# Show the integrity level of a browser-like process if one is running
Get-Process -Name chrome -ErrorAction SilentlyContinue |
    Select-Object -First 1 Id, ProcessName
```

- `whoami /priv` and `whoami /groups` show the current token state. `Select-String` filters lines of interest.
- `Get-Process -Name chrome` looks for a browser process. `-ErrorAction SilentlyContinue` avoids an error if it is absent. The pipeline prints basic information.

Expected output is a privilege table, group lines, and possibly a process row. Reading token information needs no elevation. See [[Windows-Integrity-Levels]].

## Depth level 5: advanced topics

### Browser sandbox design

Browsers separate a privileged browser process from many low privilege renderer processes. Renderers run with reduced tokens and integrity levels, and they ask the browser to perform file or network operations. Site isolation gives each site its own renderer, which limits cross site data access. This design is a large scale example of broker based sandboxing. See [[Windows-Integrity-Levels]].

### Mobile application sandboxes

Mobile operating systems assign each application a unique identity and a private data directory. Access to contacts, camera, and storage requires declared permissions granted by the user or system. The kernel enforces the boundaries. This is capability thinking at the application layer. See `07-Web-Security/` in this vault for related application security.

### Containers as sandboxes

Containers combine namespaces, capabilities, control groups, and mandatory profiles. They are lighter than virtual machines but share the host kernel. A container escape is a kernel or configuration failure. Hardening steps include dropping capabilities, using user namespaces, and applying a mandatory profile. See `03-Linux-Security/` in this vault.

### Limitations

Sandboxing cannot protect against flaws in the kernel or in the broker. It also cannot stop a sandboxed process from exhausting resources unless limits are configured. It is one layer in defence in depth. See [[Reference-Monitor]].

## Worked example: a renderer process

A browser starts a renderer to display an untrusted page. The renderer runs at low integrity, with a restricted token, no write access to user documents, and a seccomp filter that blocks most system calls. When the page tries to access a local file, the request goes to the browser process, which checks whether the site has permission. The renderer cannot open the file itself. If the renderer is compromised, the attacker is confined to a small world. See [[Complete-Mediation]].

## Comparison of sandbox mechanisms

| Mechanism | Linux | Windows | Main restriction |
|---|---|---|---|
| Fine privileges | Capabilities | Token privileges | System-wide actions |
| Mandatory control | SELinux or AppArmor | Integrity levels | Writes and flows |
| Token restriction | Seccomp and namespaces | Restricted tokens and AppContainer | Calls and resources |
| Resource limits | Control groups | Job objects | CPU, memory, processes |

## Building a small sandbox

A useful way to learn sandboxing is to design one for a small program that parses untrusted input. Begin by listing the resources the program truly needs: one input file, one output file, and perhaps a network connection. Create a dedicated account or identity for it. Remove all capabilities except those required, or grant no capabilities at all. On Linux, add a seccomp filter that permits only the system calls the program uses. On Windows, build a restricted token that removes broad groups and adds only the needed SIDs. Set a low integrity level where the platform supports it.

Then separate the privileged parts. The program should not open the output destination itself. Instead it sends a request to a broker that validates the destination against a policy and performs the write. The broker is the only component with write authority. It must validate the path, the size, and the operation before acting. A broker that trusts requests blindly is worse than no sandbox, because it concentrates power in one place. See [[Reference-Monitor]].

Test the sandbox with two accounts. The first should perform all intended tasks successfully. The second should attempt actions outside the policy and confirm denial. Include attempts to reach the broker directly and to influence its decisions. A sandbox that fails the second test is not a sandbox.

## Measuring sandbox strength

Strength is not the number of rules; it is the size of the reachable surface after compromise. Count the files the worker can read and write, the system calls it can make, the capabilities it holds, and the identities it can reach. Compare with the same program unsandboxed. A good sandbox reduces each number sharply. Track these counts as the program evolves so that a new dependency does not silently widen the boundary.

## Sandboxes and updates

Application updates are a common source of sandbox drift. A new version may read a new configuration path or use a new system call. If the profile or filter is not updated, the application breaks and an administrator may disable the sandbox to restore service. Build update handling into the change process: test the new version in a lab with the sandbox enforced, update the rules deliberately, and only then deploy. Keep the previous profile so a rollback does not leave the application unsandboxed. See [[AppArmor-Profiles]].

## Worked example: a document viewer

A document viewer parses files from untrusted sources. Its designer runs the parser in a worker with no access to the user's home directory and no network permission. The worker can read only the file the user explicitly opened, passed to it as a descriptor by the broker. If the parser is compromised through a malformed document, the attacker can read that one document but cannot open others, cannot send data over the network, and cannot change settings. The broker handles printing and saving after checking the user's intent. The sandbox turns a full compromise of the parser into a contained event. See [[Complete-Mediation]].

## Comparison with other isolation tools

A virtual machine emulates hardware and can run a different operating system. It is a strong boundary but costly in memory and management. A container shares the host kernel and uses namespaces and capabilities; it is lighter but escapes depend on kernel flaws. A process sandbox confines one program with tokens, levels, profiles, and call filters; it is the lightest and most fine grained. Choose according to the trust level of the workload and the cost you can afford. Untrusted code from the internet is a good candidate for a process sandbox; a whole untrusted application stack may justify a virtual machine.



## Scenario review

A sandbox is a claim about the reachable surface of a program after it is compromised.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A parser is compromised by a malformed document; list what the broker must prevent.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A sandbox allows write to a directory it also reads broadly; explain the weakness.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An update adds a system call; describe how the sandbox is updated without being disabled.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Sandbox: a boundary that limits the resources a program can reach
- Broker: a privileged component that validates requests from a worker
- Attenuation: reducing the authority of a capability before passing it on
- AppContainer: a Windows token with capability SIDs for store applications
- Seccomp filter: a kernel filter that restricts available system calls
- Confused deputy: a helper that acts without checking the original caller

### Review questions

1. Which Linux kernel features are commonly combined to build a sandbox?
2. Which Windows features serve the same purpose?
3. Why must a broker validate every request it receives?
4. How do you measure the strength of a sandbox after a compromise?
5. Why do application updates often cause sandbox drift?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Treating a sandbox as a complete security boundary against kernel flaws.
- Giving the broker too broad a set of allowed operations.
- Running untrusted child processes with the parent's full rights.
- Ignoring resource exhaustion as a denial of service path.

## Summary

Application sandboxing confines untrusted code with a combination of reduced privileges, mandatory controls, call filters, and brokers. Linux uses capabilities, namespaces, seccomp, and LSM modules; Windows uses restricted tokens, integrity levels, and AppContainer. Keep the broker interface small and layer the controls.

## References

- [Microsoft Learn: AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainers) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: seccomp](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SC-7 and AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Least-Privilege]] and [[Windows-Integrity-Levels]].
