---
title: Linux Capabilities
aliases:
  - Linux Capabilities
  - Capabilities Linux
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Capabilities

> [!info]+ Key idea
>
> Linux capabilities split the power of root into separate privileges, such as binding a low network port or changing the system clock. A process can hold one narrow capability without holding all root rights, which supports least privilege.

## Introduction and purpose

Traditionally a Unix process was either privileged or not. The privileged process, with effective UID 0, could do everything. This was convenient but coarse: a program that only needed to bind port 80 had to run as root, giving it power to read any file and change any setting. If that program was compromised, the attacker received all of root's power.

Linux capabilities divide root's power into named units. A process can hold CAP_NET_BIND_SERVICE to bind low ports without holding CAP_DAC_OVERRIDE to bypass file permissions. The kernel checks the specific capability for each privileged operation. This is a practical application of least privilege at the process level. See [[Least-Privilege]] and [[Privilege-Escalation-AC]].

> [!note]+ Not object capabilities
>
> These capabilities are named privileges stored in process credentials, not unforgeable tokens for objects. The phrase capability here has a narrower meaning than in capability based security theory. See [[Capability-Based-Access-Control]].

## Depth level 1: fundamentals

### What a capability represents

Each capability authorises a class of privileged operations. Examples include CAP_CHOWN for changing file ownership, CAP_DAC_OVERRIDE for bypassing file permission checks, CAP_NET_BIND_SERVICE for binding privileged ports, CAP_SYS_TIME for changing the system clock, and CAP_SYS_MODULE for loading kernel modules. The list is defined by the kernel. See the `capabilities(7)` manual page.

### Per-process sets

Each process carries several capability sets: permitted, effective, and inheritable. The permitted set is the maximum the process may use. The effective set is what the kernel actually checks. The inheritable set controls what can pass to children across an exec. A process can lower its effective set without losing permitted rights, then raise them again later.

### File capabilities

An executable file can carry capabilities that are granted when it runs. This is an alternative to the set-user-ID bit. A file capability can give a program exactly one privilege instead of full root identity. Use `getcap` to inspect them. See [[SUID]].

## Depth level 2: technical internals

### Kernel checks

When a privileged operation is attempted, the kernel checks whether the effective set contains the required capability. For file permission checks, CAP_DAC_OVERRIDE allows bypassing read and write checks, and CAP_DAC_READ_SEARCH allows bypassing read and search checks. Root normally has all capabilities, which is why it can perform all privileged actions. See [[Linux-File-Permissions]].

```mermaid
flowchart TD
    A["Process requests privileged operation"] --> B["Kernel identifies required capability"]
    B --> C{"Effective set contains capability"}
    C -->|No| D["Deny operation"]
    C -->|Yes| E["Perform operation"]
    E --> F["Audit if configured"]
```

The check is independent of file modes and user IDs. This allows a non-root process to perform one privileged action.

### Transitions across exec

When a process executes a new program, capabilities are recalculated. Rules combine the process inheritable set, the file inheritable set, and the file permitted set. The result determines the new permitted and effective sets. A privileged program can use these rules to launch a child with fewer rights. Tools that drop privileges rely on this behaviour.

### Ambient capabilities

An ambient set allows capabilities to pass across an exec to an unprivileged program without file capabilities. It is useful when a launcher wants a child to keep one narrow privilege. The rules are carefully defined to avoid accidental escalation. Most administrators do not need to set ambient capabilities directly.

## Depth level 3: security analysis

### Reducing attack surface

A service with only CAP_NET_BIND_SERVICE cannot read `/etc/shadow` because it lacks the capability to bypass file checks and is not root. A compromise is therefore contained. This is the main security value of capabilities. It also simplifies auditing: list the capabilities of a service and you know its privileged scope. See [[Linux-UID-and-GID]].

### Dangerous capabilities

Some capabilities are almost as powerful as root. CAP_SYS_ADMIN is a broad set of administrative operations, and CAP_SYS_MODULE allows loading kernel code. Granting either effectively gives high privilege. CAP_DAC_OVERRIDE bypasses file permissions. Treat these as equivalent to root for risk purposes.

### Capability inheritance mistakes

File capabilities on a program in a user writable directory are dangerous because the user can change the program. Audit file capabilities outside system paths. Ambient capabilities can surprise a launcher by passing rights to children that should not have them. Test transitions in a lab.

### Detection

Audit tools can list process capabilities and file capabilities. Alert on new file capabilities on unexpected binaries and on processes holding dangerous capabilities. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Install `libcap2-bin` if the tools are missing.

### Inspecting capabilities

```bash
# Show capabilities of the current shell
getpcaps $$

# Show capabilities of a specific process
getpcaps 1234

# Show file capabilities on a system binary
getcap /usr/bin/ping 2>/dev/null || echo "no file capabilities"

# List all files with capabilities in a lab tree
getcap -r /opt/lab
```

- `getpcaps $$` prints the capability set of the shell. `$$` is its process ID.
- `getcap /usr/bin/ping` shows file capabilities; many distributions grant CAP_NET_RAW here.
- `getcap -r /opt/lab` walks a directory recursively.

Expected output is a capability name list in a form such as `cap_net_raw+ep`. The `+ep` suffix means effective and permitted. Common errors include a missing tool package. No special rights are needed to inspect.

### Dropping and setting capabilities

```bash
# Run a command with a reduced capability set using capsh
capsh --drop=cap_sys_admin,cap_dac_override -- -c 'id'

# Show that the shell cannot bind a low port after dropping rights
capsh --drop=cap_net_bind_service -- -c 'getpcaps $$'

# Set a narrow file capability in the lab
sudo setcap cap_net_bind_service+ep /opt/lab/server-helper
getcap /opt/lab/server-helper

# Clear the capability
sudo setcap -r /opt/lab/server-helper
```

- `capsh --drop=...` starts a shell with named capabilities removed. The `-- -c` form runs a command.
- `setcap cap_net_bind_service+ep file` adds a file capability. `+ep` sets effective and permitted bits.
- `setcap -r file` removes all file capabilities.

Expected output includes a reduced capability list and a file capability line. Keep these commands in the lab. Changing capabilities on real binaries can break services. See [[Process-Credentials-Linux]].

## Depth level 5: advanced topics

### Capabilities and systemd

Service units can declare capability sets with directives such as AmbientCapabilities and CapabilityBoundingSet. This lets an administrator give a service exactly the rights it needs without running as root. A bounding set limits what the service may acquire even if a binary requests more. See `03-Linux-Security/` in this vault.

### Capabilities in containers

Container runtimes use a default capability set and allow administrators to drop or add capabilities. Removing CAP_SYS_ADMIN is a common hardening step. Containers with broad capabilities are closer to host root. See `03-Linux-Security/` in this vault.

### Capabilities and user namespaces

User namespaces interact with capabilities: a process that is root inside a namespace may hold capabilities within that namespace but not on the host. The kernel tracks which namespace a capability applies to. This limits the power of container root. See [[Linux-UID-and-GID]].

### Comparison with SUID

| Aspect | SUID | File capabilities |
|---|---|---|
| Power granted | All rights of file owner | Single named privilege |
| Identity change | Effective UID changes | UID unchanged |
| Audit visibility | Visible in mode | Visible with getcap |
| Risk if flawed | Often full root | Limited to granted capability |

## Worked example: binding a privileged port without root

A small service needs to listen on port 443. Instead of running as root, the administrator adds CAP_NET_BIND_SERVICE to the service binary with `setcap`. The service runs as an unprivileged user. It can bind the port but cannot read root only files or load modules. If an attacker exploits the service, the damage is limited. Verify with `getcap` and confirm the process runs as the service user with `ps`. See [[Least-Privilege]].

## Capability sets in detail

Each process carries three capability sets that determine what it may use. The permitted set is the ceiling: a process can never use a capability outside it. The effective set is what the kernel checks for a privileged operation. The inheritable set controls which capabilities can pass to a child across an exec. A process can remove a capability from its effective set and restore it later from permitted, which supports short privileged steps. It cannot add a capability that is not permitted.

File capabilities add two more sets on the executable. The file permitted set is added to the new process permitted set when the file is executed, subject to the bounding set. The file inheritable set is combined with the process inheritable set to decide what passes to children. An ambient set on the process allows capabilities to survive an exec of an ordinary program without file capabilities. These rules are intricate, so prefer simple configurations and verify the result with `getpcaps` rather than reasoning from memory.

The bounding set is a process wide limit. Even if a file requests a capability, the capability cannot be gained if it is absent from the bounding set. Services often set a narrow bounding set so that an executed helper cannot acquire dangerous rights. See [[Process-Credentials-Linux]].

## Auditing capabilities

Audit both file capabilities and process capabilities. A file capability on an unexpected binary is a finding, especially if the binary is in a user writable directory. A process holding a dangerous capability is a finding if its role does not require it. Record the owner of each file capability and the reason. Compare snapshots over time so that a new capability appears as a change. See [[Access-Control-Auditing]].

## Capabilities in service design

A service that needs to bind a privileged port should hold only the capability for that action. A service that needs to read a protected file should hold the capability to bypass the relevant check, or better, should run as an account with a DACL that grants that file. Prefer ordinary permissions over a capability wherever possible, because permissions are visible in file metadata and easier to audit. Use a capability only when no object based rule can express the need. See [[Least-Privilege]].





## Applied practice

The best way to make the ideas in Linux Capabilities stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A capability grants power but does not describe which object it may be used on.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[Process-Credentials-Linux]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[Privilege-Escalation-AC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Splitting root power into named units lets a process do one privileged thing without doing everything.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A file has CAP_NET_BIND_SERVICE; explain why it is safer than set-user-ID root.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A process holds a capability in permitted but not effective; predict a check.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A helper in a writable directory has a file capability; describe the finding.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Permitted set: the ceiling of capabilities a process may use
- Effective set: capabilities the kernel checks for an operation
- Inheritable set: capabilities that can pass across an exec
- Bounding set: process wide limit on gainable capabilities
- Ambient set: capabilities that survive an exec of an ordinary program
- File capability: a capability granted when a file is executed

### Review questions

1. How do the three process capability sets differ?
2. Why is CAP_SYS_ADMIN close to full root power?
3. How do file capabilities replace a set-user-ID bit?
4. What does the suffix +ep mean in getcap output?
5. Why should a service hold only the capability it needs?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Granting CAP_SYS_ADMIN and assuming it is narrow. It is broad.
- Forgetting that root has all capabilities, so dropping UID alone may not drop rights.
- Setting file capabilities on a binary in a user writable directory.
- Confusing Linux capabilities with capability based security tokens.

## Summary

Linux capabilities split root's power into named privileges held in process credentials. They support least privilege by letting a process perform one privileged operation without full root rights. File capabilities replace set-user-ID for narrow needs. Audit dangerous capabilities and file capabilities, and use bounding sets in services.

## References

- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: capabilities](https://www.kernel.org/doc/html/latest/security-guide/capabilities.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [setcap(8) — Linux manual page](https://man7.org/linux/man-pages/man8/setcap.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-25.
- [[SUID]] and [[Process-Credentials-Linux]].
