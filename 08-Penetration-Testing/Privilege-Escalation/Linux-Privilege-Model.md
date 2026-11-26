---
title: Linux Privilege Model
aliases:
  - Linux Privilege Model Architecture
  - Linux Credential Model
tags:
  - penetration-testing
  - privilege-escalation
  - linux
  - architecture
type: architecture
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# Linux Privilege Model

> [!info]+ Key idea
>
> The Linux privilege model attaches credentials to processes and policies to objects. An access decision compares the two. Understanding the exact fields and transitions explains why configuration mistakes become escalation paths.

> [!warning]+ Authorization boundary
>
> Inspect process credentials and object metadata only in an authorized lab. Do not use this knowledge to access real files or processes outside the lab.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, field names, and output shapes are illustrative and were not executed on a live host.

This note is the architecture reference for Linux privilege. [[Linux-Privilege-Escalation]] is the practical hub; this note explains the model in depth. OS design background belongs to `06-Operating-System-Security/`. The value here is the exact chain from login to access decision, including identifiers, groups, capability sets, file bits, and mandatory policy. Each later mechanism note refers back to this chain.

## 1. Fundamentals

### The subject and the object

A subject is an active process. An object is a passive entity such as a file, directory, socket, or process. Access control asks whether the subject may perform an operation on the object. Linux stores subject authority in a credential structure and object policy in metadata. The kernel performs the comparison.

### Identifiers

A process has a real user identifier and a real group identifier. It has an effective user identifier and an effective group identifier. It has a saved set-user identifier and a saved set-group identifier. It has a filesystem user identifier used for certain file checks. It has supplementary groups. Most permission checks use the effective identifier and the supplementary groups. The real identifier identifies who started the process. The saved set identifier supports temporary privilege changes.

### Capabilities

Capabilities divide superuser authority into named units. A process has inheritable, permitted, effective, bounding, and ambient capability sets. The kernel checks the effective set. The permitted set holds capabilities the process may raise. The bounding set limits what can be gained. The ambient set carries capabilities across execution under defined rules. A process with user identifier 1000 and an effective capability can perform the operation associated with that capability. A process with user identifier 0 normally has a full effective set, but a mandatory policy can still deny an operation.

### Object metadata

A file has an owner, a group, and permission bits. An access control list can add named entries. Special bits include set-user-ID, set-group-ID, and sticky. A directory's execute bit controls traversal. Its write bit controls name changes. Mount options such as `nosuid`, `noexec`, and `ro` add constraints. A mandatory access control label may add another check.

## 2. Core theory

### The Linux privilege model diagram

```mermaid
flowchart TD
  A["Login or service start"] --> B["Real UID and GID assigned"]
  B --> C["Supplementary groups attached"]
  C --> D["Effective UID and GID set"]
  D --> E["Capability sets computed"]
  E --> F["Exec of file with special bits"]
  F --> G["File mode and ACL check"]
  G --> H["LSM mandatory policy check"]
  H --> I["Allowed or denied operation"]
```

The diagram follows a subject from creation to an access decision. Login or service start creates a process with real identifiers. Supplementary groups attach. Effective identifiers are set to the real ones by default. Capability sets are computed from inheritance and configuration. When the process executes a file, special bits may change effective identifiers or add capabilities. The kernel checks file mode bits and access control lists. A Linux Security Module can still deny the operation. The final result is allow or deny. A tester reads each stage with `id`, `/proc/self/status`, `getfacl`, and `mount`.

### Fork and execute transitions

Fork copies the parent credential into the child. The child usually has the same identifiers, groups, and capability sets. Execute is more complex. The kernel reads the file's owner, group, set-user-ID bit, set-group-ID bit, and capability attributes. It computes new effective identifiers and capability sets. It applies rules about saved identifiers and bounding sets. A privileged program may deliberately drop privilege after startup by changing effective identifiers; the saved set lets it regain them if securebits allow.

### Ambient capabilities

Ambient capabilities were added to solve a problem with file capabilities. A process with a capability in its permitted set could pass it to a child only through file attributes. Ambient capabilities allow automatic inheritance across execution of ordinary programs. A process with an unexpected ambient capability can pass power to children that should not have it. A tester reads `CapAmb` in `/proc/<pid>/status`.

### Securebits

Securebits are flags that change the rules for identifier and capability transitions. They can prevent a root process from regaining dropped capabilities, or keep capabilities across a user identifier change. A hardened service uses securebits to make privilege dropping irreversible. A tester who sees surprising behavior after a transition should read the securebits value in the process status file.

### Mandatory access control

A Linux Security Module such as SELinux or AppArmor adds a policy check after the discretionary check. It can deny an operation even when identifiers and capabilities would allow it. This explains why a candidate path may fail in practice. A report should record that the policy blocked the effect. [[Kernel-Vulnerabilities-PE]] and [[Mitigation-and-Hardening-PE]] refer to this layer.

### User namespaces

A user namespace maps identifiers inside the namespace to identifiers on the host. A process may have effective user identifier zero inside while appearing as an unprivileged user outside. Capabilities inside a namespace apply only to resources owned by that namespace. [[Container-Privilege-Boundaries]] explains the container case. A tester must read both views before claiming host privilege.

## 3. Technical internals

### Reading process credentials

```bash
# Illustrative commands. NOT_TESTED on a live host.
id
cat /proc/self/status
grep -E '^(Uid|Gid|Groups|CapInh|CapPrm|CapEff|CapBnd|CapAmb|Seccomp|NoNewPrivs):' /proc/self/status
```

`id` prints identifiers and groups. `/proc/self/status` exposes kernel fields. The `grep` narrows output. Expected output is a set of numeric fields. Interpretation: `Uid` has four values for real, effective, saved set, and filesystem identifiers. `Gid` has the same structure. `Groups` lists supplementary group identifiers. Capability fields are hexadecimal masks. `Seccomp` and `NoNewPrivs` indicate restrictions. Common errors include permission denied when reading another process. Limitations include namespace-relative values.

### Reading object metadata

```bash
# Illustrative commands. NOT_TESTED on a live host.
ls -l /etc/lab.conf
getfacl /etc/lab.conf
stat /etc/lab.conf
mount | grep ' / '
```

`ls -l` shows mode, owner, and group. `getfacl` shows named entries. `stat` shows timestamps and inode data. `mount` shows mount options. Expected output is permission and filesystem metadata. Interpretation asks which process identifiers match the object's owner or group and whether mount options change the rules. A plus sign in the mode string indicates an access control list.

### The access decision in practice

For a file read, the kernel selects the class: owner, group, or others. It checks the corresponding read bit. It applies access control list entries if present. It checks whether the process has a capability that bypasses the discretionary check. It applies the mandatory policy. It returns allow or deny. For directory name changes, the kernel checks write and execute on the parent and applies the sticky bit rule. A tester who understands this sequence can predict why a candidate succeeds or fails.

### Special bits at execution

A set-user-ID executable owned by root sets the effective user identifier to zero. The real identifier stays the caller's. The saved set identifier becomes zero. A set-group-ID executable does the same for the group identifier. A file capability adds specific capabilities to the new process. A sticky bit on a directory limits deletion. A tester reads the mode string and capability attributes to identify these cases. [[SUID-and-SGID-PE]] and [[Linux-Capabilities-PE]] cover the practical analysis.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine. Create two fictional accounts and a lab directory with an access control list. Snapshot the machine. Define which files may be inspected and that no real data will be read.

### Step-by-step workflow

1. Record the current credential state with `id` and `/proc/self/status`.
2. Record the object metadata for a lab file with `ls`, `getfacl`, and `stat`.
3. Record mount options with `mount`.
4. Identify the class that applies to the current user.
5. Predict the access decision before testing.
6. Confirm with a read-only lab operation.
7. Record the prediction and observed result.
8. Restore the snapshot.

### Expected output and interpretation

Expected output is credential fields and object metadata. A correct prediction shows that the tester understands which class applies and which capability or policy changes the result. A wrong prediction is a learning opportunity: identify the field that was missed. Common errors include ignoring supplementary groups and ignoring mount options.

## 5. Advanced practice

### Extended theory: credential transitions in set-user-ID programs

A set-user-ID program starts with an effective identifier of the file owner. Many such programs immediately drop that privilege for most of their work and regain it only for a narrow operation. The saved set identifier makes this possible. A tester who observes a process with real user and effective root is seeing the state before a drop or during a privileged section. Documentation and process observation distinguish the two. [[SUID-and-SGID-PE]] covers the behavior from an offensive view.

### Extended workshop: three model cases

Case one: a standard user with supplementary group `labgroup` reads a file whose group is `labgroup` with mode 0640. The group class applies and the read succeeds. The owning user is irrelevant because the user is not the owner.

Case two: a file has mode 0600 owned by root, but a named access control list entry grants read to the lab user. The access control list grants access. Mode bits alone would predict denial. `getfacl` reveals the entry.

Case three: a file has the set-user-ID bit and is owned by root, but it resides on a mount with `nosuid`. The bit is ignored and effective identifier stays the caller's. `mount` reveals the constraint.

### Extended workshop: practice questions

1. List the identifier fields shown by `id` and explain which one controls most checks.
2. Explain the difference between permitted and effective capabilities.
3. Describe how a mandatory policy can deny an otherwise allowed operation.
4. Explain why a user namespace changes the meaning of root.
5. Predict the access decision for a file with an access control list entry.
6. State what evidence is needed to explain a surprising access result.

### Extended workshop: reporting checklist

A model-based explanation in a finding should include the process credential fields, the object metadata, the mount options, the mandatory policy status, and the predicted versus observed decision. State which field was decisive. Do not report a model explanation as a separate finding; use it to explain a configuration issue.

## Extended reference: field-by-field reading

### Identifier fields

The real user identifier identifies who launched the process. The effective user identifier controls most permission checks. The saved set-user identifier supports a temporary switch back to a previous effective value. The filesystem user identifier is used for some file access checks and is usually equal to the effective identifier. The group fields mirror this structure. Supplementary groups are always considered during access checks. A tester who records only the name from `whoami` misses most of this information.

### Capability masks

Capability masks are hexadecimal values. Each bit corresponds to a capability number. The effective mask is the one the kernel checks. The permitted mask holds capabilities that can be raised. The inheritable mask controls what can pass across execution. The bounding mask caps what the process and its children can gain. The ambient mask carries capabilities automatically across execution of ordinary programs. A process with a zero effective mask and a non-zero permitted mask is not currently using the capability. A process with a non-zero ambient mask may pass power to children. Record all five masks.

### Object fields

The owner and group decide which mode triple applies. The mode triple contains read, write, and execute bits. A named access control list entry can override the class-based result. A special bit changes identity at execution or deletion rules in a directory. Mount options can block execution or ignore special bits. A mandatory label adds another decision. A tester records each field because any one can be decisive.

### Decision examples

A process with effective user identifier equal to the file owner uses the owner bits even when a group entry would be more restrictive. A process in a supplementary group uses the group bits. A process that matches neither uses the other bits. A named access control list entry for the process user applies as an additional rule. A deny decision from a mandatory policy overrides an allow result. These examples explain cases that look contradictory at first reading.

### Lab exercise sequence

1. Record credentials with `id` and `/proc/self/status`.
2. Create a lab file owned by root with mode 0640 and a named entry for the lab user.
3. Predict the read result from the credential and object fields.
4. Read the file and record the outcome.
5. Change one field at a time in the lab and repeat the prediction.
6. Restore the snapshot.

### Practice questions

1. Explain why the filesystem user identifier is usually equal to the effective identifier.
2. Describe what a non-zero permitted mask with a zero effective mask means.
3. Explain when a named access control list entry overrides mode bits.
4. Predict the result of a read when mandatory policy denies access.
5. Explain how a `nosuid` mount changes the special bit decision.
6. State which field explains an unexpected allow result.

## Detection

Model knowledge improves detection. A rule that watches effective identifier changes can catch identity transitions that a command-name rule misses. A rule that watches new set-user-ID bits can catch control plane changes. Baseline normal transitions for administrative tools. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

The model suggests several controls. Reduce effective capabilities. Drop bounding and ambient capabilities in services. Use securebits to make privilege dropping irreversible. Remove unnecessary set-user-ID bits. Keep access control lists free of broad write entries. Apply mandatory access control on high-value hosts. Use user namespaces to reduce host authority. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Inspect only; this note requires no lab changes. If demonstration files were created, remove them and restore the snapshot. Keep only approved evidence.

## Summary

Linux privilege is a comparison between process credentials and object metadata. Identifiers, groups, capability sets, special bits, mount options, and mandatory policy all participate. Read each with `id`, `/proc`, `getfacl`, and `mount`. Model understanding explains why a misconfiguration becomes a path.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for the Linux privilege model. The routine works on Linux and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are effective identifier, capability sets, and cat /proc/self/status. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- effective identifier: the starting fact that gives the rest of the analysis context.
- capability sets: the condition that makes a configuration meaningful rather than merely unusual.
- mandatory policy: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use id and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with getfacl and follow the path they name.
4. What does cat /proc/self/status add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A root-owned file with a named access control list entry was readable by a lab user even though the mode bits suggested denial. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [SELinux documentation — Red Hat](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/) — Red Hat. Accessed 2026-11-26.
