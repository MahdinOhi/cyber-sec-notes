---
title: Service Misconfigurations on Linux
aliases:
  - Service Misconfigurations Linux
  - systemd Unit Privilege Analysis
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

# Service Misconfigurations on Linux

> [!info]+ Key idea
>
> A service runs continuously under an identity chosen by its unit file. If the executable, its configuration, or its environment is writable by a less privileged user, that user can influence a long-lived privileged process.

> [!warning]+ Authorization boundary
>
> Inspect and modify service definitions only in an authorized lab. Do not alter production services, do not restart real services, and do not use a lab service to access data outside the lab.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, unit snippets, and output shapes are illustrative and were not executed on a live host.

Modern Linux hosts use systemd for most services. A unit file states which binary runs, under which user, with which environment and security settings. Older hosts use SysV init scripts. Both models create a privileged process from configuration stored on disk. This note explains how to enumerate services, how to read unit files, which misconfigurations matter, and how to validate a path with harmless lab markers. [[Cron-and-Scheduled-Tasks-Linux]] covers scheduled execution; [[PATH-Hijacking]] covers name resolution; [[Writable-Files-and-Directories]] covers the writable link.

## 1. Fundamentals

### What a service definition contains

A systemd service unit has sections. The `[Service]` section holds `ExecStart`, `User`, `Group`, `WorkingDirectory`, `Environment`, `EnvironmentFile`, and sandboxing directives. The `[Unit]` section holds description and dependency metadata. The `[Install]` section says when the service is enabled. A missing `User` directive normally means the service runs as root. A drop-in file under `/etc/systemd/system/<name>.d/` can override parts of the unit, so the on-disk unit and the effective unit may differ. `systemctl cat <name>` shows the merged result.

A SysV init script is a shell script under `/etc/init.d/`. Its content is executable logic, so permission errors on the script matter directly. Some systems use both models through compatibility layers. Record which init system is in use.

### Why services matter for privilege

A service is a persistent privileged process. It may start at boot and run as root or a service account. If any input to that process is writable by a standard user, the user has a durable influence over privileged behavior. Unlike a cron job, the influence may apply immediately after a restart or reload. The tester checks the binary, its directory, configuration files, environment files, and any helper it invokes.

### Common misconfigurations

- `ExecStart` points to a binary in a writable directory.
- `EnvironmentFile` is owned by a non-privileged user.
- `User` is set to a privileged account unnecessarily.
- Capabilities are granted broadly through `AmbientCapabilities` or `Capabilities`.
- Sandboxing directives are absent on a network-facing service.
- A helper invoked by the service uses a bare command name and a weak PATH.
- A socket unit exposes a privileged service through a world-writable socket path.

### Read-only first

`systemctl list-units`, `systemctl status`, and `systemctl cat` are read-only. They should be the first tools used. State changes in a service require authorization and should happen only in a lab. Restarts can disrupt other lab services, so use a controlled machine.

## 2. Core theory

### Service identity and privilege

The `User` directive decides the account under which the service process runs. Running a service as root is sometimes necessary, for example when binding a low port without capabilities. Often it is a legacy choice. A service account with a narrow capability is safer. A tester records the configured user and the observed process owner. A mismatch may indicate a stale process after a configuration change, which needs a restart to take effect.

### ExecStart and executable resolution

`ExecStart` should be an absolute path. systemd does not search PATH for the executable in the same way a shell does, which is a useful protection. A relative path or a path into a writable directory reintroduces the risk. A tester checks the exact path string, the file's owner and mode, and the directory's permissions. A writable parent directory allows replacement even when the file itself is root-owned, unless the sticky bit or another control prevents it.

### Environment files

`EnvironmentFile=` reads a plain-text file of variable assignments. A service that uses a variable to choose a path or command can be redirected by someone who can write that file. The file's ownership and mode are therefore as important as the binary. A common lab case places the environment file in a development directory owned by a standard user. The fix moves it to `/etc` with root ownership and mode 0600.

### Sandboxing as a boundary

systemd provides directives that reduce what a service can do. `NoNewPrivileges` prevents gaining new capabilities through execution. `ProtectSystem` makes parts of the filesystem read-only for the service. `PrivateTmp` gives the service a private temporary directory. `ProtectHome` hides user home directories. `CapabilityBoundingSet` limits capabilities. These controls can break an escalation path even when a configuration mistake exists. A tester should read them before declaring a path confirmed.

### Sockets and timers

A socket unit activates a service when a connection or message arrives. The socket path may be in a writable directory. A service activated by a timer was covered in [[Cron-and-Scheduled-Tasks-Linux]]. Both are part of a complete service review. List them with `systemctl list-units --type=socket` and `list-units --type=timer`.

## 3. Technical internals

### Enumerating services

```bash
# Illustrative commands. NOT_TESTED on a live host.
systemctl list-units --type=service --all
systemctl list-unit-files --type=service
systemctl list-units --type=socket --all
ps -eo user,pid,ppid,comm --forest
```

The first command lists loaded services and their state. The second lists installed units. The third lists sockets. `ps` shows the actual process owner and parent. Expected output is a table of unit names, load state, and description. Interpretation asks which services run as root or a privileged account and which have binaries in writable locations.

Common errors include a unit that is loaded but inactive, and a process that still runs with an old configuration. Record both. Limitations include containers where systemd is not present and SysV-only systems. Use `service --status-all` and `/etc/init.d/` in those cases.

### Reading the effective unit

```bash
# Illustrative commands. NOT_TESTED on a live host.
systemctl cat lab-backup.service
systemctl show lab-backup.service -p User -p ExecStart -p EnvironmentFiles
ls -la /etc/systemd/system/lab-backup.service.d/
```

`systemctl cat` prints the main unit and all drop-ins. `systemctl show` prints selected properties. Listing the drop-in directory shows override files. Expected output is the merged configuration. Interpretation focuses on `ExecStart`, `User`, `EnvironmentFile`, and sandboxing directives. A drop-in that adds an `ExecStart` override is significant because it may replace the trusted command.

### Checking file permissions

```bash
# Illustrative commands. NOT_TESTED on a live host.
ls -l /usr/local/sbin/lab-backup
getfacl /usr/local/sbin/lab-backup
namei -l /usr/local/sbin/lab-backup
ls -l /etc/lab/lab.env
```

These checks show the binary, its ACL, its parent path components, and the environment file. Expected output is permission strings. Interpretation identifies the weakest writable component. A binary with mode 0755 owned by root is safe only if its parent directory is also protected.

### Safe lab demonstration

The lab defines a root service with an `ExecStart` pointing to a script in a directory writable by a standard user. The harmless replacement script writes a marker file in a root-owned directory and exits. The tester records the unit content, file permissions, and process owner. With authorization, the tester changes the script, restarts the lab service, and confirms the marker is owned by root. The original script and unit are restored, and the snapshot is reverted. No real data is read and no other service is touched.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine with systemd. Create one standard lab account. Define one root service with a writable executable and one correctly protected service. Snapshot the machine. State which service restarts are allowed and which marker path may be used.

### Step-by-step workflow

1. Record identity and init system.
2. List services, sockets, and timers.
3. Read the effective unit for each service that runs as root or a privileged account.
4. Check ownership and modes on executables, configuration, and environment files.
5. Check sandboxing directives.
6. Form a hypothesis for any writable link.
7. Validate with a harmless marker and an authorized restart.
8. Record the unit snippet, permission output, and marker metadata.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is unit definitions and permission listings. A finding requires a privileged identity, a writable input, and an observed effect. A service that runs as root but has all inputs protected is not a finding. A service with a writable executable but a strong `NoNewPrivileges` directive may still be a path because the executable itself runs as root; the directive limits escalation after execution, not the initial authority. Record the distinction.

### Common errors

- Reading the unit file but ignoring drop-ins.
- Assuming a stopped service cannot matter. It may start at boot or on a socket event.
- Restarting a service without authorization.
- Ignoring sandboxing that blocks the observed effect.
- Treating a service account as root without checking its capabilities and group membership.

## 5. Advanced practice

### Extended discussion: comparing service models

systemd units are declarative. They describe state and let the manager enforce it. SysV init scripts are imperative. They contain shell logic that runs at start and stop. A permission error in an init script gives direct control of root-executed shell code. A permission error in a systemd unit gives control of the declared executable or environment. Both models also support service-specific accounts. A reviewer moving between distributions should not assume the same file layout.

Container services differ again. A container entrypoint may run as root inside a namespace, and the runtime settings decide which capabilities survive. A service definition inside an image can be overridden at deployment. [[Container-Privilege-Boundaries]] covers the runtime view.

### Extended discussion: worked cases

Case one: a root service reads `LAB_TARGET` from `/etc/lab/lab.env`, which is owned by the lab user. The service writes to that path. Changing the value to a marker path produces a root-owned marker. Root cause is the environment file ownership. Remediation moves the file to root ownership with mode 0600 and restarts the service.

Case two: a service runs as `www-data` with `AmbientCapabilities=CAP_NET_BIND_SERVICE`. This is a deliberate narrow grant and the binary is protected. No path exists from a standard user. The tester records it as reviewed and expected.

Case three: a root service calls a helper by bare name from a script, and the environment includes a writable directory first. The helper resolves to a user-supplied file. Root causes are the bare-name call and the environment order. [[PATH-Hijacking]] covers the resolution detail.

### Extended discussion: practice questions

1. Use `systemctl cat` on a lab service and identify every file it reads at startup.
2. Explain why a drop-in can change the effective `ExecStart`.
3. Identify a service running as root and list three inputs a user might influence.
4. Explain what `NoNewPrivileges` does and what it does not do.
5. Show that a writable parent directory can allow replacement of a protected binary.
6. Describe how to verify that a hardening change did not break the service.

## Extended workshop: reading a service like a reviewer

### Step one: establish the effective definition

A reviewer starts with the merged definition, not the file that looks most obvious. Run `systemctl cat` and read every line. Note the unit's description, its dependencies, and its install target. Then run `systemctl show` for properties that may be set by defaults rather than by visible lines. A property with an empty value may still have a meaningful default. Record the unit's active state and substate, because a failed service may restart automatically and repeat its behavior. If a drop-in directory exists, read each file in lexical order. Later drop-ins can override earlier ones. A change hidden in a drop-in is a common root cause that a quick file read misses.

### Step two: enumerate every input

List every file and directory the service uses. The executable, its parent directories, environment files, configuration files, sockets, log directories, and helper programs all belong on the list. For each, record owner, group, mode, access control list, and mount options. A service that reads a configuration directory recursively may consume a file added later by a user. A service that writes logs into a shared directory may follow a symbolic link. The goal is not to find a flaw immediately. The goal is to produce a complete input inventory so that no link is missed.

### Step three: identify the identity and constraints

Record the configured `User` and the observed process owner from `ps`. Note supplementary groups with `id` in a lab session for that account where permitted, or through the process status file. Read `AmbientCapabilities`, `CapabilityBoundingSet`, `NoNewPrivileges`, and filesystem protection directives. A service running as a non-root account with a narrow capability may be safe even when a file is writable. A service running as root with no sandboxing is a higher-value target. The conclusion must combine identity, inputs, and constraints rather than rely on one field.

### Step four: write the hypothesis before testing

A good hypothesis has one sentence: this process runs as this identity, reads this writable input, and would therefore perform a chosen action with that identity. If the sentence cannot be written, the candidate is not ready for validation. Record rejected candidates with the reason. A rejected candidate is evidence of careful work and saves time in later reviews.

### Step five: validate within the lab boundary

Use a marker file and the smallest possible state change. If a restart is required, confirm that the rules of engagement allow it. If a restart affects other lab services, isolate them first. Record the exact command, the time, the resulting file owner, and the process identity. Stop if the host becomes unstable. Restore from the snapshot before continuing to another candidate.

### Troubleshooting table

| Observation | Likely explanation | Safe action |
|---|---|---|
| Unit shows inactive | Service stopped or failed | Read status and logs in the lab |
| Effective unit differs from file | Drop-in override | Read every drop-in in order |
| Marker not created | Input not actually used | Recheck the input inventory |
| Marker owned by user | Service does not run as expected | Recheck `User` and process owner |
| Write blocked | Filesystem protection or mount option | Record the constraint and stop |
| Restart fails | Dependency or configuration error | Restore snapshot and report |

### Reporting checklist

A service finding should include the effective unit snippet, the service identity, the full input inventory for the relevant file, the permission evidence, the marker result, and the rejected alternatives. State whether a restart was performed and who authorized it. State the sandboxing directives that were present. If a directive would block the demonstrated effect, do not claim the path. Distinguish a service configuration problem from a general permission problem: the root cause is the unit that chose the writable input, even if the directory permission is also weak.

### Practice questions

1. Explain why `systemctl cat` is more reliable than reading a single unit file.
2. List five inputs of a lab service and identify who can write each.
3. Explain what `NoNewPrivileges` prevents and what it does not prevent.
4. Describe how a drop-in could change the effective executable.
5. Show that a writable parent directory can allow replacement of a protected binary.
6. Write a one-sentence hypothesis for one candidate and list the evidence needed to confirm it.

## Additional evidence notes

Keep the merged unit output, the property output, the permission listing for every input, and the marker metadata in one evidence folder. Record whether a restart was performed and who authorized it. Confirm after restoration that the service uses its original executable and environment. A reviewer should be able to follow the chain from unit to writable input to observed effect.

## Detection

Useful signals include a change to a service unit or drop-in, a change to a service binary or environment file, a service starting an unexpected child process, and a privileged process loading code from a writable directory. `auditd` can watch writes under systemd configuration directories. File integrity monitoring can detect binary changes. Central logs prevent local tampering. Correlate a configuration change with the next service start. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Run services under dedicated accounts with the smallest rights that work. Use absolute paths in `ExecStart`. Keep binaries, units, drop-ins, and environment files owned by root. Apply sandboxing directives such as `NoNewPrivileges`, `ProtectSystem`, `ProtectHome`, `PrivateTmp`, and a narrow capability bounding set. Remove unused sockets and services. Review unit files after package updates. Centralize service logs. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Restore original unit files, drop-ins, binaries, and environment files from the snapshot. Delete markers and test scripts. Confirm that services start correctly and that no test restarts remain. Keep only approved evidence. Report any unreverted change.

## Summary

Service definitions are control plane files. Enumerate units with `systemctl`, read the merged definition with `systemctl cat`, and check every file the service reads or executes. Look for writable links and privileged consumers. Validate with harmless markers in an authorized lab and restore the machine.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Linux service misconfigurations. The routine works on Linux and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are effective unit, writable input, and namei -l. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- effective unit: the starting fact that gives the rest of the analysis context.
- writable input: the condition that makes a configuration meaningful rather than merely unusual.
- sandboxing: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use systemctl cat and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with systemctl list-units and follow the path they name.
4. What does namei -l add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A root service read an environment file owned by a lab user, and a harmless marker proved user influence over a root action. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [systemd.service — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org. Accessed 2026-11-26.
- [systemd.exec — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — freedesktop.org. Accessed 2026-11-26.
- [systemctl — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org. Accessed 2026-11-26.
- [systemd.socket — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html) — freedesktop.org. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
