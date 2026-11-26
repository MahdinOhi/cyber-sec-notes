---
title: Local vs Remote Privilege Escalation
aliases:
  - Local and Remote Privilege Escalation
  - Privilege Escalation Access Paths
tags:
  - penetration-testing
  - privilege-escalation
  - access-control
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: beginner
created: 2026-11-26
updated: 2026-11-26
---

# Local vs Remote Privilege Escalation

> [!info]+ Key idea
>
> Local privilege escalation starts with code execution on the host and changes the identity or privilege level there. Remote privilege escalation starts over a network and ends with a higher privilege level on the target. The starting position changes the preconditions, the evidence, and the defensive controls.

> [!warning]+ Authorization boundary
>
> Remote techniques require explicit written scope for the target address and the hours of testing. Local techniques require authorized access to the host. Never probe or attack a system outside the engagement scope.

> [!note]+ Validation label
>
> NOT_TESTED. All commands, addresses, and output shapes in this note are illustrative. No network or host activity was performed while writing this note.

This note separates two phases that students often merge. Module 06 covers remote code execution validation. This module covers local analysis after a foothold. A remote flaw in a high-privilege service can produce both at once, and a remote foothold in a low-privilege service leads directly into local work. Clear language about the starting point prevents confusion in reports and keeps the tester inside the authorized boundary.

## 1. Fundamentals

### Local privilege escalation

Local privilege escalation assumes the tester already runs code on the target. The tester may have a shell as a standard user, a web application account, or a service account. The work is to inspect the host and find a path to a stronger identity. Every action stays on that host. The commands in this module are mostly local commands.

Examples from later notes include a writable sudo rule, a cron script in a writable directory, a token with a powerful privilege, and an unpatched kernel. The common feature is local access as the starting precondition.

### Remote privilege escalation

Remote privilege escalation starts without local code execution. The tester sends requests over a network to a service and causes code to run with a higher privilege level than intended. A buffer overflow in a root-owned network daemon is a classic example. A misconfigured remote management interface that executes commands as SYSTEM is another.

Remote escalation belongs mainly to Module 06, because it is an exploitation result. This module references it only to explain the handoff. The phrase remote privilege escalation should never be used to describe a local sudo mistake. Precision matters.

### The handoff point

The boundary between the phases is code execution on the host. Before that boundary, the tester works with packets, services, and protocol behavior. After it, the tester works with identities, files, processes, and configuration. A report should name the handoff explicitly. For example: a validated service flaw produced a shell as `svc_web`; local analysis then found a writable cron script that ran as root. Each clause maps to one phase.

### Why the distinction matters

The distinction affects four things:

1. Authorization. Network activity against a target needs explicit scope. Local work needs authorized host access.
2. Preconditions. Remote paths depend on reachable services and versions. Local paths depend on configuration and identity.
3. Evidence. Remote evidence is request and response data. Local evidence is command output and file metadata.
4. Remediation. Remote fixes involve patching and exposure reduction. Local fixes involve configuration and least privilege.

## 2. Core theory

### Starting privilege determines the path

A remote service often runs as a dedicated account. That account may have few rights on the host. The local phase then starts from a narrow context. A remote flaw in a service that runs as root or SYSTEM starts the local phase at the top, so local escalation is unnecessary. The tester still records the service account, because it affects what data the service can reach.

### Attack surface differs by position

Remote attack surface is the set of reachable network services. Local attack surface is the set of objects a local process can reach: files, services, interprocess communication, kernel interfaces, and delegated commands. A host can be exposed remotely yet resist remote escalation, while still falling quickly to local escalation. The reverse also occurs. Both assessments are needed for a complete result.

### Trust boundary crossing

Remote escalation crosses a network trust boundary and a privilege boundary in one step. Local escalation crosses only the privilege boundary. This is why remote escalation often receives higher severity, but severity also depends on exposure and business context. An internal service reachable only from a lab segment may be less urgent than a local misconfiguration on a host that stores sensitive data.

### The chain model

A full assessment can be expressed as a chain:

1. Reachability. The tester can reach the service.
2. Validation. A weakness produces code execution.
3. Context. The resulting process runs as a particular identity.
4. Local analysis. The tester maps boundaries on the host.
5. Impact. The tester documents what the strongest reached identity enables.

Each link has its own evidence. If a link is missing, the chain stops and the report says so. This model keeps a tester from claiming impact that was not demonstrated.

## 3. Technical internals

### How remote code becomes a local context

When a remote service process executes code, the new code runs inside that process and inherits its token or credentials. On Linux the process has a real and effective user identifier, supplementary groups, and capabilities. On Windows the process has an access token. Any child process inherits a derived version. Local escalation analysis begins by measuring that inherited context.

On Linux, `id`, `whoami`, and `cat /proc/self/status` show the context. On Windows, `whoami /all` and PowerShell `Get-Process -IncludeUserName` show it. These commands are read-only and safe in a lab. [[Linux-Native-Enumeration-Commands]] and [[Windows-Native-Enumeration-Commands]] list the full command sets.

### Network service account properties

Remote service accounts often have properties that shape the local phase. Some cannot log on interactively. Some have a non-interactive shell. Some are members of special groups such as `www-data`, `iis_IUSRS`, or a domain service account group. Group membership can matter more than the account name. enumerate it with `groups` on Linux and `whoami /groups` on Windows. A service account in a privileged group can make a local escalation path unnecessary.

### Kernel interfaces and namespaces

A local process can reach kernel interfaces that a remote process cannot reach until it has code execution. Device files, `/proc` entries, system calls, and loadable module interfaces are local attack surface. Containers complicate this: a process inside a container reaches a restricted view of the kernel, and the container configuration decides which boundaries exist. [[Container-Privilege-Boundaries]] covers that variation.

### Listening sockets from the local view

After gaining local access, a tester lists listening sockets with `ss -tulpn` on Linux or `Get-NetTCPConnection -State Listen` on Windows. This is not a remote scan. It is a local observation that explains which services run on the host and which identities own them. A service listening only on loopback can still be a local escalation target through a weak local client or an exposed management endpoint.

## 4. Practical implementation

### Lab architecture for the handoff exercise

Use an isolated host-only network with two virtual machines: an attacker machine and a deliberately vulnerable target. The target runs a lab service with a known validation path from Module 06 and two local misconfigurations. Snapshot both machines. Use only lab-only addresses such as the reserved documentation ranges. Never route the lab to a production network or the internet.

### Phase one: remote validation in the lab

The remote portion follows Module 06 methodology. The tester confirms reachability, identifies the service version, and validates the weakness with the smallest harmless proof. Do not deploy malware or cause denial of service. Record the request, the response, and the resulting process identity.

Illustrative observation commands in the attacker machine:

```bash
# Illustrative. NOT_TESTED. Lab-only address.
ip addr show
ping -c 2 192.0.2.10
```

`ip addr show` confirms the lab interface address. `ping` confirms basic reachability. Some services block Internet Control Message Protocol (ICMP) echo requests, so a failed ping does not prove the host is down. Record that limitation.

### Phase two: local context capture

After the validated foothold, capture the local context immediately. This prevents later changes from confusing the evidence.

Linux lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
whoami
id
groups
ps -ef --forest
ss -tulpn
cat /proc/self/status | head -n 20
```

`ps -ef --forest` shows process parents and children. `ss -tulpn` shows listeners with process names when the tester has permission. `/proc/self/status` shows process credential fields including Uid, Gid, groups, and capability sets. Some fields hide information without root. Record that fact.

Windows lab commands:

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /all
Get-Process | Select-Object Id,ProcessName,Path
Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,CommandLine
Get-NetTCPConnection -State Listen
```

The process queries show owner, path, parent, and command line. A service running as SYSTEM with a command line pointing to a writable folder is a candidate. `Get-NetTCPConnection` shows local listeners. Some fields require elevation, so an access denied message is an expected outcome.

### Phase three: safe local classification

Use the worksheet from [[Horizontal-vs-Vertical-Privilege-Escalation]]. For each candidate, write the trust relationship and choose a harmless marker. Validate only if the rules of engagement permit state changes in the lab. Keep the marker minimal. Restore the snapshot afterward.

### Interpretation checklist

- Did the remote step produce a local process, or only a response?
- Which identity owns that process?
- Is the identity stronger than a standard user already?
- Which local candidates are reachable from that identity?
- Did any step cross to another host? If so, stop unless scope allows it.
- What evidence would convince a reviewer who did not watch the test?

## 5. Advanced practice

### RemotePrivEsc without local shell

Some remote results do not provide a shell. A command injection may return only output. A file write may place a harmless marker in a web root. In such cases the tester cannot run local enumeration commands. The report must stop at the demonstrated result. Do not infer local escalation from service account names alone. State the missing precondition.

### Chaining across trust zones

An enterprise lab may allow a remote foothold on a perimeter host, then local escalation there, then an authorized move into an internal segment. Each transition needs its own authorization. This module stops at the host boundary. Lateral movement belongs to `08-Penetration-Testing/Post-Exploitation/`. State the boundary in the scope section of the report.

### Exposure reduction as remediation

Remote paths are often removed by reducing exposure rather than by changing the vulnerable code. Restrict the service to a management network, disable unused modules, and enforce authentication. Local paths are removed by configuration change. A mature remediation plan applies both. Verify by repeating both the remote and local steps.

### Measurement with threat models

Map the two phases to MITRE ATT&CK. Remote validation often maps to initial access or execution. Local escalation maps to tactic TA0004. This mapping helps a reader place the work in a larger model. It does not replace the specific evidence in the finding.

## Detection

Remote escalation detection lives at the network and service layer. Watch for malformed requests, crashes of network services, and service processes that spawn shells or interpreters. Endpoint telemetry is the bridge: a network-facing service that starts `sh`, `cmd.exe`, or PowerShell is a strong signal. Local escalation detection lives at the host layer. Watch for identity changes, new privileged processes, and changes to privileged configuration. Correlate the two. A service crash followed by a privileged child process is far more meaningful than either signal alone. Centralize logs so a host-local change cannot erase evidence. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Reduce remote exposure with firewalls, network segmentation, patching, and service minimization. Run network services as low-privilege dedicated accounts with no interactive logon where possible. On Linux, use systemd sandboxing such as `ProtectSystem`, `PrivateTmp`, and `NoNewPrivileges`. On Windows, use managed service accounts, restrict token privileges, and isolate services. For local paths, apply the controls in [[Mitigation-and-Hardening-PE]]. Verify each control by repeating both phases in the lab.

## Cleanup

Stop any helper listeners started for the exercise. Remove uploaded marker files. Restore snapshots on both machines. Confirm the lab network remains isolated. Keep only evidence required by the engagement and store it according to the data handling rules. Record any deviation that could not be restored and notify the lab owner.

## Summary

Remote escalation starts over the network and ends with higher privilege. Local escalation starts with code on the host. The handoff point is code execution and the identity of the resulting process. Capture that identity first, then analyze local boundaries. Keep each phase authorized, evidenced, and restored.

## Vocabulary used in this note

A foothold is the position obtained when code execution succeeds. It is not a synonym for administrative access. Context is the identity and privilege state of the process that holds the foothold. Boundary is the enforcement point that separates two contexts. Scope is the written authorization that names systems and activities. These four terms should appear precisely in a report. A sentence such as "we gained a foothold as the lab service account and crossed a local boundary to root" is clearer than "we got root through the service".

## Worked lab handoff

A complete lab example makes the boundary clear. The lab uses two virtual machines on a host-only network. The target runs a deliberately vulnerable lab service that listens on a documentation-range address. The tester has written authorization naming the address, the service, and the test window.

Phase one is remote. The tester confirms reachability with a local interface check and a ping. A failed ping is recorded as inconclusive because the lab service may not answer Internet Control Message Protocol echo requests. The tester identifies the service version from its banner and validates the known weakness with the smallest harmless proof defined by the lab exercise. The result is code execution inside the service process. The tester records the request, the response, and the process identity observed through the foothold.

Phase two is local. The first commands capture context: `whoami`, `id`, `groups`, `ps -ef --forest`, and `/proc/self/status`. The output shows a service account with a restricted shell. The tester lists delegated commands with `sudo -l` and finds none. The tester lists scheduled jobs and finds a root cron job that calls a script in a directory writable by the service account. A harmless marker file proves the path. The identity changes from the service account to root. The class is vertical and the phase is local.

Phase three is reporting. The finding states that a remote weakness produced a foothold as a named lab service account, and that a local cron configuration then allowed root execution. Two root causes are recorded: the unpatched service and the writable cron script. Two remediations are recommended: patch the service and restrict the script directory. A reviewer can see exactly where the remote phase ended and the local phase began.

## Preconditions and failure modes

| Phase | Required precondition | Common failure | How to record it |
|---|---|---|---|
| Remote | Reachable service in scope | Firewall blocks the address | Record the address and the observed refusal |
| Remote | Known weakness version | Service is patched | Record the version and the advisory check |
| Local | Code execution on host | Remote step produced output only | Stop and state the missing shell |
| Local | Readable identity state | Tools unavailable | Record the missing command and fallback used |
| Local | Authorized state change | Rules of engagement forbid it | Stop at enumeration and state the limitation |

A failed precondition is not a negative finding about security. It is a limitation of the test. Writing it down keeps the report honest.

## Practice questions for the lab

1. In the lab, identify the service account that owns the foothold process. Explain why that identity matters more than the service name.
2. List three facts you can learn with local commands that you cannot learn from the remote service response alone.
3. A remote flaw returns command output but no interactive shell. Which local checks are impossible, and what can still be reported?
4. Explain why an unpatched service and a writable cron script are two separate findings even when they form one chain.
5. Describe how you would verify that a remediation removed both the remote and the local path.
6. Identify one signal that would appear in network telemetry and one that would appear in host telemetry for this chain.

## Reporting the two phases

Keep remote and local evidence in separate sections of the report. The remote section includes request and response data, version evidence, and the exact scope statement. The local section includes identity output, file metadata, process listings, and marker evidence. A single combined section invites a reader to assume that the remote flaw alone produced root, which may not be true. Cross-reference the two sections with a short chain statement.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for local versus remote escalation. The routine works on Linux and Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are foothold, handoff point, and whoami /groups. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- foothold: the starting fact that gives the rest of the analysis context.
- handoff point: the condition that makes a configuration meaningful rather than merely unusual.
- chain evidence: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use whoami and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with ps -ef --forest and follow the path they name.
4. What does whoami /groups add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A lab service flaw produced a shell as a service account, and a local cron script then allowed root execution. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [ss(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [Get-NetTCPConnection — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft. Accessed 2026-11-26.
