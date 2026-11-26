---
title: Container Privilege Boundaries
aliases:
  - Container Privilege Boundaries
  - Container Escape Concepts
tags:
  - penetration-testing
  - privilege-escalation
  - containers
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# Container Privilege Boundaries

> [!info]+ Key idea
>
> Containers share the host kernel and rely on namespaces, control groups, capabilities, and security profiles for isolation. Root inside a container is not the same as root on the host. A misconfigured runtime can collapse that difference.

> [!warning]+ Authorization boundary
>
> Test container boundaries only on a disposable lab host you own. Do not escape a shared container, do not access other tenants, and do not run container exploits against production clusters.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, configuration lines, and output shapes are illustrative and were not executed on a live host.

Containers package an application and its dependencies into an isolated process. They are lighter than virtual machines because they share the host kernel. Isolation comes from kernel features rather than a separate operating system instance. This note explains those features, the difference between container root and host root, common boundary failures, and how to analyze them safely in a lab. [[Linux-Capabilities-PE]] covers capabilities; [[Linux-Privilege-Model]] covers the credential model. OS-level isolation background belongs to `06-Operating-System-Security/`.

## 1. Fundamentals

### What a container is

A container is a process whose view of the system is restricted. The runtime configures namespaces, which isolate resources such as process identifiers, mounts, network interfaces, and users. Control groups, often shortened to cgroups, limit resource use. Capabilities restrict privileged operations. Security profiles such as seccomp and AppArmor or SELinux restrict system calls and access. Together these form the boundary.

A container image contains a filesystem and metadata such as the entrypoint and environment. When the image runs, the runtime creates a container from it. A writable layer sits above the image layers. A bind mount can map a host path into the container.

### Container root versus host root

A process with user identifier zero inside a container has full rights inside its namespace. Whether it has rights on the host depends on user namespace mapping. In a typical default configuration, container root maps to host root, but capabilities are dropped and namespaces restrict what the process can reach. In a user namespace configuration, container root may map to an unprivileged host user. A tester must read the runtime configuration rather than assume.

### Boundary failures

- Privileged mode gives the container most host capabilities and weakens isolation.
- Host mounts expose host paths inside the container.
- A mounted container runtime socket lets a container control the host runtime.
- Excessive capabilities such as `CAP_SYS_ADMIN` allow powerful kernel operations.
- A missing seccomp profile allows a wider system call surface.
- A container running as host root with a writable host mount can write host files.
- In orchestration, an over-privileged service account token lets a pod act on cluster resources.

### Safe validation principle

Use a disposable lab host with no other tenants. Create a deliberately over-permissioned container. Use a harmless marker file to prove that a boundary was crossed. Do not access other containers, do not read host secrets, and do not affect the cluster. Restore the host snapshot after the test.

## 2. Core theory

### Namespaces

A namespace wraps a global resource so that processes inside see an isolated instance. Process identifier namespaces hide host processes. Mount namespaces isolate filesystem mounts. Network namespaces isolate interfaces and routing. User namespaces map user and group identifiers between container and host. A process may be root inside a user namespace while appearing as an unprivileged user on the host. A tester records which namespaces are in use.

### Control groups

Control groups limit and measure resource use. They are not a security boundary by themselves, but they affect availability. A container that can modify its cgroup settings may escape a resource limit. A tester records cgroup configuration as part of the environment. Resource limits belong in a hardening review.

### Capabilities in containers

Runtimes drop most capabilities by default. A privileged container retains a much wider set. A tester reads the effective capability set inside the container with `/proc/self/status` and compares with the host view. A capability that seems harmless inside a namespace can be powerful when combined with a host mount. [[Linux-Capabilities-PE]] explains capability sets.

### Security profiles

Seccomp filters system calls. AppArmor and SELinux restrict file and process access. A container with no profile has a wider kernel attack surface. A tester records the profile name from the container metadata or runtime inspection. A missing profile is a hardening finding even when no exploit is demonstrated.

### Orchestration boundaries

In Kubernetes, a pod runs one or more containers under a service account. Role-based access control decides what that account can do through the API. A token mounted into the pod authenticates the account. If the account has broad rights, compromising the pod can affect cluster resources. A tester analyzes this only in a disposable lab cluster. [[Active-Directory-Privilege-Escalation-Concepts]] covers a different directory privilege model, but the idea of delegated authority is similar.

## 3. Technical internals

### Inspecting a container from inside

```bash
# Illustrative commands. NOT_TESTED on a live host.
id
cat /proc/self/status | grep -E 'Cap|Uid|Gid'
cat /proc/self/cgroup
mount | head -n 30
cat /proc/1/cgroup
```

`id` shows identifiers. `/proc/self/status` shows capabilities. `/proc/self/cgroup` shows cgroup membership. `mount` shows mounts and may reveal host paths. `/proc/1/cgroup` shows the namespace context of the container init. Expected output is a small set of lines. Interpretation asks whether the identifiers map to host root, which capabilities are effective, and whether host paths are mounted.

### Inspecting runtime configuration from the lab host

```bash
# Illustrative commands. NOT_TESTED on a live host.
docker inspect lab-container
docker ps --no-trunc
```

`docker inspect` prints the container configuration including mounts, capabilities, and privileged flag. `docker ps` lists running containers. Expected output is structured metadata. Interpretation focuses on `Privileged`, `CapAdd`, `Binds`, and the entrypoint. A tester must own the host and have authorization. Common errors include an unavailable command when a different runtime is used. Adapt the command to the lab runtime.

### Safe lab demonstration

The lab runs a container with a bind mount from a host directory that is writable by the container user. The tester records the mount from `docker inspect` and from `mount` inside the container. With authorization, the tester creates a harmless marker file through the mount and confirms it appears on the host with the expected owner. No host secret is read and no other container is touched. The container is removed and the host snapshot restored.

A second lab case uses a container with the runtime socket mounted. The tester identifies the socket path in the mount list and records it as a critical exposure. The tester does not use the socket to control the host outside the lab-defined harmless check. The finding describes the mount and the resulting authority.

## 4. Practical implementation

### Lab preparation

Use a disposable virtual machine with a container runtime installed. Create a lab-only image with fictional data. Start one container with a harmless host bind mount and one hardened container. Snapshot the host. Define which container actions are permitted and which marker path may be used.

### Step-by-step workflow

1. Record host and container identity.
2. Inspect the container configuration from the host.
3. Inspect namespaces, capabilities, and mounts from inside.
4. Check security profile settings.
5. Identify host mounts and runtime sockets.
6. Form a hypothesis about a writable host path or excessive capability.
7. Validate with a harmless marker in the lab.
8. Record the configuration, marker metadata, and namespace view.
9. Remove the container and restore the host snapshot.

### Expected output and interpretation

Expected output is configuration metadata and a marker file. A finding requires a boundary weakness and an observed effect on the host view. A container root process with no host mount may be contained. A container with a writable host mount can affect the host. Interpretation must state whether user namespace remapping was in use.

### Common errors

- Assuming container root equals host root without checking mapping.
- Ignoring mount options such as read-only.
- Treating a capability inside a namespace as equivalent to host capability.
- Testing on a shared cluster.
- Forgetting to remove test containers.

## 5. Advanced practice

### Extended theory: defense in depth

Container isolation works best as a stack. A narrow capability set limits kernel operations. A seccomp profile limits system calls. A read-only root filesystem limits writes. A non-root user inside the container reduces the value of an escape. A user namespace maps root to an unprivileged host user. Each layer removes one path. A tester should record which layers are present and which are missing. A finding that notes several missing layers is more useful than one that notes a single flag.

### Extended workshop: three lab cases

Case one: a container runs with a host bind mount that is writable. A harmless marker written inside appears on the host. Confirmed boundary crossing. Remediation makes the mount read-only or removes it.

Case two: a container runs privileged with no host mount. The tester records the broad capability set as a hardening finding. Without a demonstrated host effect, the report states the risk without claiming escape.

Case three: a container runs as root inside a user namespace with a narrow capability set and no host mount. The tester records the configuration as expected. No finding.

### Extended workshop: practice questions

1. Explain why container root is not automatically host root.
2. Identify two namespaces relevant to a boundary review.
3. Explain what a bind mount changes about the boundary.
4. Describe why seccomp reduces risk.
5. Explain why a runtime socket mount is sensitive.
6. State the evidence needed to confirm a container-to-host path.

### Extended workshop: reporting checklist

Include the container identifier, the image, the runtime configuration, the namespace and capability view, the mount list, the security profile, the marker result, and the cleanup confirmation. State that the host was disposable and no other tenant was affected. Separate the runtime configuration finding from any application finding inside the container.

## Extended study guide

### Glossary of container terms

A container is a restricted process with an isolated view of resources. An image is a packaged filesystem and metadata. A layer is a read-only filesystem diff in an image. A writable layer is the container's own changes. A namespace isolates a resource class such as processes or mounts. A control group limits resource use. A capability is a specific kernel authority. A bind mount maps a host path into a container. A runtime socket is an interface for controlling the container runtime. A seccomp profile filters system calls. A mandatory access control profile limits file and process access. A service account is an identity used by pods in an orchestrator. Admission control is a policy check at deployment time. A lab host is a disposable machine owned by the tester.

### Questions and answers

1. Why does a container share the host kernel? Because it is a restricted process, not a separate operating system instance.

2. Why is container root different from host root? User namespaces can map identifiers, and capabilities are normally reduced.

3. Which namespaces matter for a boundary review? Process, mount, network, and user namespaces are the most relevant.

4. Why is a host bind mount significant? It exposes a host path to the container process and can allow host writes.

5. Why is a runtime socket mount sensitive? It can let the container control the host runtime.

6. What does seccomp do? It filters which system calls a process may make, reducing kernel surface.

7. Why is privileged mode risky? It grants a wide capability set and weakens several isolation layers.

8. Why should a tester avoid a shared cluster? Other tenants could be affected by a boundary test.

9. What evidence proves a container-to-host path? The mount configuration plus a harmless marker visible on the host.

10. What should be restored after the test? The container set, host directories, and the host snapshot.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Root inside container | Expected default mapping | Check capabilities and mounts |
| Host path not visible | Bind mount absent | Record configuration |
| Marker not on host | Mount read-only or wrong path | Record limitation |
| Capability appears effective | Namespace context | Compare with host view |
| Runtime command unavailable | Different runtime | Use lab runtime docs |

### Cross-reference map

Capabilities are covered in [[Linux-Capabilities-PE]]. Credentials are covered in [[Linux-Privilege-Model]]. File permissions on host paths are covered in [[Writable-Files-and-Directories]]. Directory authority is covered in [[Active-Directory-Privilege-Escalation-Concepts]]. Detection of container configuration drift is covered in [[Privilege-Escalation-Detection]]. Use the container identifier and mount path as common identifiers.

### Reporting checklist

Include the container identifier, the image name, the runtime configuration, namespace and capability observations, the full mount list, the security profile, the marker result with host ownership, and the cleanup confirmation. State that the host was disposable and no other tenant was affected. Separate runtime configuration findings from application findings.

## Detection

Useful signals include a container started with privileged mode, a new host bind mount, a container process with unexpected capabilities, a runtime socket mounted into a container, and writes to host paths from container processes. Runtime audit logs and host telemetry provide these signals. In orchestration, admission control can record policy violations. Central logging prevents local tampering. Baseline normal deployment configurations. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Avoid privileged mode. Drop all capabilities and add back only those required. Use seccomp and mandatory access control profiles. Run containers as non-root users. Enable user namespace remapping where practical. Mount host paths read-only when possible. Do not mount the runtime socket into containers. Use read-only root filesystems. In orchestration, apply minimal service account permissions and admission policies. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove test containers and marker files. Restore host directories from the snapshot. Confirm no test images or mounts remain. Keep only approved evidence. Report any unreverted change.

## Summary

Container isolation depends on namespaces, cgroups, capabilities, and security profiles. Container root is not host root unless configuration collapses the boundary. Inspect configuration from the host and state from the container. Validate with harmless markers on a disposable host and restore the snapshot.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for container privilege boundaries. The routine works on Linux and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are namespace, capability, and docker inspect. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- namespace: the starting fact that gives the rest of the analysis context.
- capability: the condition that makes a configuration meaningful rather than merely unusual.
- bind mount: the property that decides whether a control still applies after a change.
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
3. How do you identify the privileged consumer? Read process and configuration listings with mount and follow the path they name.
4. What does docker inspect add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A container with a writable host bind mount wrote a marker that appeared on the disposable host. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [Docker security — Docker documentation](https://docs.docker.com/engine/security/) — Docker. Accessed 2026-11-26.
- [Kubernetes security — Kubernetes documentation](https://kubernetes.io/docs/concepts/security/) — Kubernetes community. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [seccomp — Linux kernel documentation](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux kernel community. Accessed 2026-11-26.
- [MITRE ATT&CK, Container Administration Command T1611](https://attack.mitre.org/techniques/T1611/) — MITRE. Updated 2026. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
