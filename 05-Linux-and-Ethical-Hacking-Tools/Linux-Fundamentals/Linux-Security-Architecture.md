---
title: Linux Security Architecture
aliases:
  - Linux security model
  - Linux security stack
tags:
  - linux
  - security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Security Architecture

> [!info]+ Key idea
> Linux security is not one control but a stack of independent layers: identity and discretionary permissions, privileged-operation splitting through capabilities, mandatory access control through kernel security modules, process and resource isolation through namespaces and control groups, syscall filtering through seccomp, packet filtering through Netfilter, and evidence collection through the audit subsystem. Each layer answers a different question and fails in a different way, so understanding the stack means understanding where one layer stops and the next begins.

## Fundamentals: what "security architecture" means in Linux

A security architecture is the set of mechanisms a system uses to decide who may do what, and to limit the damage when a decision goes wrong. Linux builds this from several mechanisms that were added at different times in its history. They coexist rather than replace one another.

The oldest layer is discretionary access control, usually shortened to DAC. Every process runs with a user identifier (UID) and one or more group identifiers (GIDs). Every file has an owner UID, an owner GID, and a set of permission bits (read, write, execute for owner, group, and others). The kernel compares the process identifiers with the file metadata and computes a decision. "Discretionary" means the owner of an object can change its permissions, which is both the strength and the weakness of the model.

The next layer separates the single all-powerful root account into about forty distinct privileges called capabilities. A process that needs to bind to a low port can be granted only that privilege instead of full root. Capabilities are described in [[Linux-Capabilities]].

The third layer is mandatory access control, shortened to MAC. Here an administrator-defined policy, not the file owner, makes the final decision. Linux supports MAC through Linux Security Modules, abbreviated LSM. The two widely deployed implementations are [[SELinux]] and [[AppArmor]]. DAC decisions happen first; the LSM can still say no afterwards. A process that passes DAC can be denied by MAC, but a process denied by DAC never reaches the MAC check.

The fourth layer is isolation. [[Linux-Namespaces]] split global resources such as process IDs, mount points, and network interfaces into separate views. [[Control-Groups]] limit how much CPU, memory, and I/O a group of processes may consume. Together they form the technical basis of containers.

The fifth layer is syscall restriction. [[Seccomp]] lets a process install a filter that the kernel applies to every system call it makes. If a compromised service never needs `socket()`, the filter can make that call impossible even though the process itself is malicious.

The sixth layer is network control. The kernel packet filtering framework is called [[Netfilter]], and its two main user interfaces are [[nftables]] and [[iptables]]. Packet filtering decides which connections may reach a host or pass through it.

The seventh layer is evidence. The [[Audit-Framework]] records security-relevant events independently of application logs, and [[Linux-Logging]] explains how those records are stored and queried.

Finally, two layers operate before and beneath the running system. [[Secure-Boot-Linux]] establishes a chain of trust from firmware to bootloader to kernel, and [[LUKS]] protects data at rest. Memory protections such as [[ASLR-Linux]], [[DEP-NX-Linux]], and [[Stack-Canaries]] make memory corruption exploitation harder.

> [!important]+ Why the layering matters
> No single layer is sufficient. DAC cannot stop a root process. Capabilities cannot confine a process that holds all of them. SELinux cannot help if it is in permissive mode. Seccomp cannot fix a logic flaw in the application. Defence comes from overlapping layers with different failure modes.

## Historical development

Early Unix had a simple model: root could do everything, ordinary users could not. This was adequate for multi-user time-sharing systems but dangerous for network-facing services, which often needed one privileged operation at startup and then ran as root for their entire lifetime.

Capabilities appeared in the Linux kernel in the late 1990s (formally merged around kernel 2.2) to split root privilege. SELinux originated in a US National Security Agency research project and was merged into the mainline kernel in 2003. AppArmor was developed by Immunix and later Novell, and was merged into mainline Linux in 2010. Namespaces arrived gradually: mount namespaces in kernel 2.4.19, PID and IPC namespaces in 2.6.19, network namespaces in 2.6.24, and user namespaces in 3.8. Control groups were merged in 2.6.24. Seccomp was introduced in 2.6.12 in a very limited form and became practical with seccomp-BPF in 3.5. nftables was merged in 3.13 as a successor to iptables.

This history explains a common source of confusion: older documentation describes a world with only DAC and root, while modern systems combine seven or eight mechanisms at once.

## Technical internals: how a request is checked

When a process asks the kernel to open a file, the kernel performs a predictable sequence of checks. The diagram below shows the decision path.

```mermaid
flowchart TD
    A["Process calls open on a path"] --> B["Kernel resolves path to inode"]
    B --> C["Discretionary access control check"]
    C -->|"Denied"| Z["Return permission denied"]
    C -->|"Allowed"| D["Capability check for special operations"]
    D -->|"Missing capability"| Z
    D -->|"Present or not needed"| E["LSM hook SELinux or AppArmor"]
    E -->|"Policy denies"| Z
    E -->|"Policy allows"| F["Audit record emitted if rule matches"]
    F --> G["File descriptor returned"]
```

Read the diagram from top to bottom. Path resolution turns a human-readable name into an inode (the on-disk data structure that represents the file). The DAC check compares UID, GID, and mode bits. Only if DAC succeeds does the kernel ask whether a special capability is required, for example `CAP_DAC_OVERRIDE` when bypassing file permissions. The LSM hook then applies the mandatory policy. Finally, if an audit rule matches the event, a record is written before the file descriptor is returned.

The same pattern applies to most security-sensitive operations. Network sockets pass through Netfilter hooks. Process creation passes through LSM hooks. System calls pass through seccomp before the kernel does any real work, because seccomp is the cheapest check and can reject a call immediately.

### The role of user space

The kernel makes decisions but does not decide policy by itself. User-space tools load policy into the kernel:

- `setcap` writes capability metadata into extended file attributes.
- `sestatus` and `setenforce` inspect and change the SELinux enforcement state.
- `aa-status` reports loaded AppArmor profiles.
- `unshare` creates namespaces; `nsenter` joins them.
- `systemd-run` launches transient units with property-based sandboxing.
- `nft` and `iptables` compile human-readable rules into kernel filter instructions.
- `auditctl` installs audit rules; `ausearch` queries the resulting log.

A useful mental model is that the kernel provides enforcement mechanisms and user space provides configuration. If configuration is wrong, the mechanism still works correctly but enforces the wrong thing.

### Trust boundaries

A trust boundary is a point where data or control passes from one security domain to another. Important Linux trust boundaries include:

- The syscall boundary between user space and kernel space. Anything crossing it must be validated by the kernel.
- The container boundary between a namespace and the host. A process that escapes its namespace reaches the host's full view.
- The network boundary between an interface and the host firewall. Packets crossing it are subject to Netfilter hooks.
- The boot boundary between firmware, bootloader, and kernel. [[Secure-Boot-Linux]] verifies signatures at each step.
- The disk boundary between ciphertext and plaintext. [[LUKS]] handles this translation.

## Security analysis: attack surface and failure modes

An attacker who gains code execution in a user process inherits that process's identity, capabilities, namespaces, seccomp filter, MAC label, and network position. Exploitation therefore targets one of three things: a bug that crosses a boundary, a misconfiguration that leaves a boundary open, or a legitimate privilege that is broader than necessary.

Common failure scenarios include the following.

A service runs as root with no capability reduction. A remote code execution flaw immediately gives full host control. Detection uses `ps -eo user,pid,cmd` and a review of service unit files. Remediation uses `User=`, `CapabilityBoundingSet=`, and `NoNewPrivileges=` in systemd units, plus [[Linux-Capabilities]] drop lists.

A MAC system is installed but permissive. `getenforce` returning `Permissive` on a RHEL-family host means SELinux logs violations but does not block them. Detection is a one-line check; remediation is a policy fix followed by `setenforce 1`. On Debian and Ubuntu, the equivalent mistake is an AppArmor profile in complain mode, visible through `aa-status`.

A container shares the host PID or mount namespace or runs privileged. This effectively removes isolation. Detection uses `docker inspect` for `Privileged`, `pid: host`, and bind mounts of `/`. Remediation is to remove those options and add seccomp and read-only root filesystems.

A firewall is permissive on the assumption that "something else" blocks traffic. Detection uses `nft list ruleset` and `iptables -S` to confirm the live rules rather than the configuration file. Remediation is a default-deny policy with explicit exceptions.

Audit rules are absent, so intrusion has no evidence trail. Detection uses `auditctl -l` and checking whether `auditd` is active. Remediation is to install rules for identity changes, privilege escalation, and sensitive files.

> [!warning]+ Authorized practice only
> Exercises that test these failures belong in a local virtual machine on a private network such as `192.168.56.0/24`, or in a disposable container. Never test firewall bypass, privilege escalation, or container escape against a system you do not own or have written permission to test. Use dummy credentials and synthetic data.

### Least privilege as a design rule

Least privilege means granting exactly the access needed for a task, for the shortest practical time. In Linux this is expressed through several concrete techniques:

- Run services under a dedicated unprivileged user rather than root.
- Grant individual capabilities instead of full root, then drop the bounding set.
- Confine the process with an SELinux domain or AppArmor profile.
- Add a seccomp filter that allows only the syscalls the program actually uses.
- Place the service in its own namespaces and cgroup.
- Restrict network reachability with nftables or iptables.

These measures are complementary. Reviewing a host means checking all of them, not stopping when one looks correct.

## Practical: surveying a host's security posture

The commands below work on Ubuntu 24.04 and Kali 2025.x unless noted. Most require root; the few that do not are marked.

Check identity and privilege level:

```bash
id
whoami
sudo -l
```

`id` prints the effective UID, GID, and all groups. `sudo -l` lists the commands the current user may run with elevated privilege, which is a common finding during a local privilege-escalation review.

List processes and their owners:

```bash
ps -eo user,pid,ppid,stat,cmd --sort=user
```

Inspect a specific process's security attributes:

```bash
PID=1
grep -E '^(Uid|Gid|CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/$PID/status
cat /proc/$PID/1/attr/current 2>/dev/null
```

`CapEff` and `CapBnd` show effective and bounding capability sets. `NoNewPrivs` indicates whether the process may gain new privileges through setuid executables. `Seccomp` reports the filter mode. The `attr/current` file exposes the LSM label.

Check running security modules:

```bash
cat /sys/kernel/security/lsm
```

On a typical Debian or Ubuntu system this produces a comma-separated list such as `capability, lockdown, apparmor`. On Fedora it commonly includes `selinux`.

Check namespace membership:

```bash
ls -l /proc/self/ns
```

Check kernel hardening settings:

```bash
sudo sysctl kernel.randomize_va_space
sudo sysctl kernel.kptr_restrict
sudo sysctl kernel.dmesg_restrict
sudo sysctl fs.protected_symlinks
sudo sysctl fs.protected_hardlinks
sudo sysctl net.ipv4.conf.all.rp_filter
```

Check the firewall state:

```bash
sudo nft list ruleset
sudo iptables -S
```

Check the audit subsystem:

```bash
sudo auditctl -s
sudo auditctl -l
```

Check service sandboxing properties on a systemd host:

```bash
systemctl show ssh.service \
  -p User -p CapabilityBoundingSet -p NoNewPrivileges \
  -p PrivateTmp -p ProtectSystem -p RestrictAddressFamilies
```

### Expected output and interpretation

`nft list ruleset` with no rules prints an empty table list or nothing at all, which means no nftables filtering is active. `auditctl -s` reports `enabled 0` if auditing is off. `cat /sys/kernel/security/lsm` listing only `capability` means no MAC system is active, which is normal on minimal installations but a gap on internet-facing hosts.

> [!tip]+ Verify the live state, not the config file
> A configuration file can be edited without reloading the service. Always verify the running state with the inspection command that reads from the kernel: `nft list ruleset`, `iptables -S`, `auditctl -l`, `getenforce`, and `aa-status`.

## Advanced: enterprise integration and detection engineering

In larger environments these controls are managed centrally. Configuration management tools such as Ansible, Puppet, and Chef deploy sysctl settings, sudoers rules, and firewall rules. Container orchestrators generate namespace, cgroup, seccomp, and capability settings from pod specifications. Host intrusion detection systems read kernel events through eBPF or audit and compare them with policy.

Detection engineering turns the controls into alert sources. Useful signals include:

- A process gaining a capability it did not previously hold, derived from repeated `/proc/1234/status` sampling or audit `CAPSET` records.
- An SELinux denial spike from `ausearch -m avc` or a jump in AppArmor rejections in `dmesg`.
- A namespace created by an unexpected binary, visible through audit `CLONE_NEWNS` or `unshare` execution events.
- Changes to `nft` or `iptables` rules, visible through audit rules on `/usr/sbin/nft` and `/usr/sbin/iptables` execution.
- Modifications to kernel parameters through `auditctl -w /proc/sys -p wa`.
- Execution of `setcap` or `chmod u+s`, which changes privilege semantics on disk.

A practical starting rule set on an authorized lab host is:

```bash
sudo auditctl -w /etc/passwd -p wa -k identity
sudo auditctl -w /etc/shadow -p wa -k identity
sudo auditctl -w /etc/sudoers -p wa -k scope
sudo auditctl -w /etc/sudoers.d/ -p wa -k scope
sudo auditctl -a always,exit -F arch=b64 -S setuid,setgid -k privilege
sudo auditctl -w /proc/sys -p wa -k kernel_tuning
```

Each `-w` installs a filesystem watch, `-p wa` watches writes and attribute changes, and `-k` assigns a search key. The `-a always,exit` form attaches a syscall rule on exit for 64-bit binaries.

### Trade-offs and limits

Stronger isolation costs compatibility. A strict seccomp profile may break a program that loads a plugin at runtime. A restrictive MAC policy needs maintenance whenever the application changes. Disabling user namespaces reduces container escape surface but also prevents unprivileged container runtimes. Enabling `kernel.yama.ptrace_scope=2` blocks debugging tools that developers rely on. Every hardening decision should be tested against the application's real workload before deployment.

Performance effects are usually small for DAC, capabilities, and seccomp, because the checks are simple bitmap or filter operations. MAC policy decisions and audit logging have larger costs, especially when audit rules are broad and events are frequent.

## Summary

Linux security is best understood as a set of overlays on a base Unix permission model. Identity and DAC decide the ordinary case. Capabilities divide root power. LSM modules add mandatory policy. Namespaces and cgroups provide isolation and resource limits. Seccomp narrows the syscall interface. Netfilter controls packets. Audit records what happened. Boot verification and disk encryption protect the system before and after it runs. A defender who checks each layer with the corresponding verification command can find the gap that an attacker would exploit.

## References

- [Linux kernel security documentation](https://docs.kernel.org/security/index.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux Security Modules documentation](https://docs.kernel.org/security/lsm.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux capabilities man page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Namespaces man page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat SELinux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Ubuntu AppArmor documentation](https://documentation.ubuntu.com/server/how-to/security/apparmor/) — Canonical, current. Accessed 2026-11-25.
- [CIS Distribution Independent Linux Benchmark](https://www.cisecurity.org/benchmark/distribution_independent_linux) — Center for Internet Security, current. Accessed 2026-11-25.
- [NIST SP 800-123 Guide to General Server Security](https://csrc.nist.gov/pubs/sp/800/123/final) — NIST, 2008. Accessed 2026-11-25.
- [MITRE ATT&CK for Linux](https://attack.mitre.org/matrices/enterprise/linux/) — MITRE, current. Accessed 2026-11-25.
