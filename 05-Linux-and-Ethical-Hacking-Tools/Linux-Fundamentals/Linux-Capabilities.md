---
title: Linux Capabilities
aliases:
  - Linux capabilities
  - capsh
  - getcap and setcap
tags:
  - linux
  - security
  - privileges
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Capabilities

> [!info]+ Key idea
> Linux capabilities split the single all-powerful root account into roughly forty independent privileges, so a process can be given exactly the one privilege it needs instead of unrestricted superuser access. A service that binds to port 443 needs `CAP_NET_BIND_SERVICE`, not full root, and a compromised service with only that capability cannot change file ownership or load kernel modules.

## Fundamentals: why root needed to be divided

Traditional Unix has a binary privilege model. A process whose effective UID is 0 can do everything: read any file, change any owner, send any signal, reconfigure the network, and load kernel code. A process with any other UID is subject to ordinary discretionary access control. This sharp distinction creates a bad trade-off for network daemons. A web server often needs to bind to a port below 1024 at startup. Under the old model it had to start as root, perform that one privileged operation, and then drop UID. Any bug in the code that runs before the drop, or any failure to drop, yields full host compromise.

Capabilities replace the single switch with a set of named flags. The kernel checks the relevant flag at each sensitive operation instead of checking whether the UID is zero. For backward compatibility, a process with effective UID 0 normally has all capabilities, and setting UID 0 from another UID grants all capabilities. That compatibility is why capabilities are an improvement rather than a complete redesign.

A capability is a kernel-level permission bit. Common examples include:

- `CAP_NET_BIND_SERVICE` binds to TCP and UDP ports below 1024.
- `CAP_NET_RAW` uses raw sockets and packet capture.
- `CAP_NET_ADMIN` changes interface, routing, and firewall configuration.
- `CAP_CHOWN` changes file ownership.
- `CAP_DAC_OVERRIDE` bypasses file read, write, and execute permission checks.
- `CAP_DAC_READ_SEARCH` bypasses file read and directory search checks.
- `CAP_FOWNER` performs file operations normally restricted to the owner.
- `CAP_SETUID` and `CAP_SETGID` change process user and group identifiers.
- `CAP_SYS_ADMIN` is a broad catch-all for many administrative operations, including mounting filesystems, and is close to root in power.
- `CAP_SYS_PTRACE` attaches to and inspects other processes.
- `CAP_SYS_MODULE` loads and unloads kernel modules.
- `CAP_SYS_BOOT` reboots the host.
- `CAP_SYS_RAWIO` performs direct I/O to hardware and memory.
- `CAP_KILL` sends signals to processes owned by other users.
- `CAP_AUDIT_WRITE` writes records to the kernel audit subsystem.
- `CAP_AUDIT_CONTROL` configures the audit subsystem.
- `CAP_IPC_LOCK` locks memory pages, which is needed by some database and cryptographic applications.
- `CAP_SYS_NICE` changes process priority and CPU affinity.
- `CAP_MKNOD` creates special device files.
- `CAP_LINUX_IMMUTABLE` sets the immutable and append-only file attributes.

The full list with exact semantics is maintained in the capabilities manual page referenced at the end.

> [!important]+ `CAP_SYS_ADMIN` is not a least-privilege capability
> `CAP_SYS_ADMIN` covers so many operations that it is often described as "root lite". Granting it should be treated almost as seriously as granting UID 0. Containers that run with `CAP_SYS_ADMIN` have a much larger escape surface.

## Technical internals: the five capability sets

Every thread has five capability sets. Each set is a bitmask, meaning one bit per capability.

- The permitted set is the upper bound a thread may ever hold. A thread cannot add a capability to its effective set unless it is in the permitted set.
- The effective set is what the kernel actually checks when an operation is attempted.
- The inheritable set determines which capabilities can be passed to a child process across an `execve` call.
- The bounding set limits which capabilities a thread can ever acquire, including through file capabilities. It can only be reduced, never added to, once the process is running.
- The ambient set, added in Linux 4.3, allows capabilities to be carried across `execve` for unprivileged programs without setting file capabilities. Ambient capabilities must be in both the permitted and inheritable sets.

The kernel computes the new sets during `execve` using three rules that are worth memorising:

1. New permitted equals ambient OR (file permitted AND file inheritable), further limited by the old bounding set.
2. New effective equals ambient OR (file effective AND new permitted).
3. New ambient is cleared unless the executable is privileged or the program explicitly raises it.

The practical consequence is that setting an inheritable bit on a file does not grant anything by itself. File capabilities work through the interaction of the file's permitted and effective bits. Setting only the effective bit has no effect for a non-root caller.

### Capabilities on files

Capabilities can be stored in an extended attribute named `security.capability` on an executable file. When that file is executed, the kernel grants the recorded capabilities. This is how utilities such as `ping` can open a raw socket on systems where they are not installed setuid root.

A file capability record contains three sets plus a version. Modern systems use version 3, which adds support for ambient capabilities and namespaced file capabilities. The `setcap` command writes this record; `getcap` reads it.

### Capabilities in process status

The kernel exposes capability sets through `/proc/1234/status`. Relevant fields are `CapInh`, `CapPrm`, `CapEff`, `CapBnd`, and `CapAmb`, each shown as a hexadecimal bitmask. `NoNewPrivileges` records whether the no-new-privileges flag is set, which prevents privilege gain through setuid or file-capability executables.

## Security analysis: attack surface and misuse

Capabilities reduce blast radius but introduce new configuration hazards.

The first hazard is accidental over-granting. A maintainer who cannot work out which capability is needed often adds `CAP_SYS_ADMIN` or runs the service as root. Detection uses `getcap -r /` to enumerate file capabilities and `ps` plus `/proc/1234/status` for running processes. Remediation uses a capability set narrowed to the exact syscall requirement.

The second hazard is file capability proliferation. Any file capability on a writable path is a privilege-escalation path: an attacker who can replace the binary inherits its capabilities. Detection uses `getcap -r /usr /opt /srv 2>/dev/null`. Remediation stores capability-bearing binaries in root-owned, non-writable directories and monitors changes with audit watches.

The third hazard is bounding-set inheritance. A container started with a broad bounding set lets a process inside it regain capabilities if it can execute a file-capability binary. Detection uses `capsh --print` inside the container. Remediation drops the bounding set in the container runtime or systemd unit.

The fourth hazard is `cap_dac_override` as a root equivalent for filesystem access. A process holding it can read and write almost any file regardless of mode bits, which defeats DAC-based containment. Detection and remediation are the same as above.

> [!warning]+ Authorized practice only
> Perform capability experiments in a disposable virtual machine or an unprivileged test container on a private lab network. Do not modify file capabilities on production binaries or shared systems. Use synthetic test files rather than real secrets.

### Detection with the audit framework

Capability use can be recorded by the kernel audit subsystem. A useful rule set on a lab host logs capability changes and sensitive operations:

```bash
sudo auditctl -a always,exit -F arch=b64 -S capset -k cap_change
sudo auditctl -a always,exit -F arch=b64 -S chown,fchown,lchown -k owner_change
sudo auditctl -a always,exit -F arch=b64 -S setuid,setgid -k privilege
sudo ausearch -k cap_change -i
```

`capset` is the syscall used to change capability sets. `ausearch -k` filters by the assigned key and `-i` converts numeric identifiers into readable names.

## Practical: inspecting and using capabilities

All commands below assume Ubuntu 24.04 or Kali 2025.x with `libcap2-bin` installed, which provides `capsh`, `getcap`, and `setcap`. Install it if missing:

```bash
sudo apt-get update
sudo apt-get install -y libcap2-bin
```

### Inspecting your own capability state

```bash
capsh --print
```

Purpose: print the current process's capability sets in both hexadecimal and readable form, plus the bounding set and current user. Expected output includes lines beginning `Current:` with a hexadecimal mask, `Bounding set =` with named capabilities, and `Current IAB:` showing the inheritable, ambient, and bounding relationship. No special privilege is required.

Common error: on minimal containers `capsh` may not be installed. Install the package or use `/proc/self/status` instead.

### Decoding a capability mask

```bash
capsh --decode=00000000a80425fb
```

This translates a hexadecimal mask into a comma-separated capability list. Take the value from `CapEff` in `/proc/self/status` for a real example. The mask shown is illustrative only and will differ by environment.

### Inspecting a specific process

```bash
PID=1
grep -E '^(CapInh|CapPrm|CapEff|CapBnd|CapAmb|NoNewPrivs):' /proc/$PID/status
```

Root privileges are not required to read most fields for another user's process, depending on `kernel.yama.ptrace_scope` and hidepid settings.

### Enumerating file capabilities

```bash
getcap -r /usr/bin /usr/sbin /bin /sbin 2>/dev/null
```

Purpose: recursively list every file with capability metadata. Expected output on a current Ubuntu installation typically includes `usr/bin/ping` with `cap_net_raw+ep`. The suffix `+ep` means the capability is in both the effective and permitted file sets. Other suffixes such as `+p` and `+e` are possible but `+ep` is the functional form for most tools.

Common error: running `getcap -r /` emits many permission-denied lines for protected directories; redirecting standard error keeps the output readable.

### Adding a capability to a file

Use a disposable copy, never a production binary:

```bash
cp /bin/cat /tmp/cat-capdemo
sudo setcap 'cap_dac_read_search+ep' /tmp/cat-capdemo
getcap /tmp/cat-capdemo
/tmp/cat-capdemo /etc/shadow | head -n 1
sudo setcap -r /tmp/cat-capdemo
```

Purpose: demonstrate that a file capability grants a real kernel privilege. `setcap` takes a capability specification where `+ep` sets effective and permitted bits. `getcap` confirms the metadata. Reading `/etc/shadow` through the copy succeeds because `CAP_DAC_READ_SEARCH` bypasses the mode check; the output shown is the first line of a system file and should be treated as sensitive. `setcap -r` removes the metadata.

Security implication: this demonstration shows why file capabilities must be treated as executable privilege. A writable directory containing a capability-bearing binary is an escalation path. Clean up the copy after the exercise.

### Dropping capabilities with capsh

```bash
capsh --drop=cap_net_raw,cap_sys_admin --print
```

Purpose: remove named capabilities from the bounding set for a new shell and print the resulting state. This is useful for testing whether a program truly needs a capability. If the program still works, the capability was unnecessary.

A stronger test combines dropping capabilities with dropping root:

```bash
capsh --drop=cap_dac_override,cap_dac_read_search,cap_fowner,cap_setuid,cap_setgid \
      --user=nobody -- -c 'id; cat /etc/shadow' 2>&1 | head -n 3
```

The `--user` flag changes user before executing the command. The expected result is a permission error on the shadow file, confirming the drop worked.

### Running a service with a reduced bounding set in systemd

Create a drop-in override for a lab service:

```bash
sudo systemctl edit ssh.service
```

In the editor add:

```ini
[Service]
User=sshd
CapabilityBoundingSet=CAP_NET_BIND_SERVICE CAP_CHOWN CAP_SETUID CAP_SETGID
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
```

Purpose: run the daemon as an unprivileged user, limit which capabilities it could ever acquire, grant only the low-port bind privilege through the ambient set, and block privilege gain via setuid binaries. Apply with:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.service
systemctl show ssh.service -p CapabilityBoundingSet -p AmbientCapabilities -p NoNewPrivileges
```

Common error: removing a capability the daemon actually needs causes startup failure. Inspect the journal with `journalctl -u ssh.service -n 50` to identify the denied operation, then add only the missing capability.

> [!tip]+ Find the minimum set empirically
> Start with an empty bounding set, run the application under `capsh` in a lab, and add back only capabilities that produce explicit denials in `journalctl` or `dmesg`. This produces a defensible least-privilege policy instead of a guessed one.

## Advanced: containers, ambient capabilities, and verification

Container runtimes apply capability sets at creation. A default Docker container receives a small set including `CAP_NET_BIND_SERVICE`, `CAP_CHOWN`, and `CAP_SETUID` but excludes `CAP_SYS_ADMIN`, `CAP_SYS_MODULE`, and `CAP_NET_ADMIN`. Inspect the result from inside the container:

```bash
capsh --print
grep -E '^(CapEff|CapBnd):' /proc/1/status
```

A container started with `--privileged` receives the full bounding set, which greatly weakens isolation. Detection on a host uses `docker inspect --format '{{.HostConfig.Privileged}}' labctr` and a review of orchestration manifests for `privileged: true`. Remediation removes the flag and adds explicit `capAdd` entries only where required.

Kubernetes offers similar controls through `securityContext.capabilities.drop` and `securityContext.allowPrivilegeEscalation: false`. These map to the same kernel sets described above.

### Automation: capability inventory script

A small Bash loop can inventory file capabilities across selected directories:

```bash
for d in /usr/bin /usr/sbin /usr/local/bin /opt; do
  getcap -r "$d" 2>/dev/null
done | sort -u
```

This reads capability metadata without changing anything, so it is safe on production hosts. Compare output against a baseline to detect new privileged binaries.

### Performance and limits

Capability checks are bitmask operations in the kernel hot path and have negligible cost. The main limitations are conceptual. Capabilities do not confine network access, do not restrict syscalls, and do not isolate processes. They answer only "may this thread perform this privileged operation?" A process with `CAP_NET_RAW` can still sniff the network; a process with `CAP_DAC_READ_SEARCH` can still read broadly. Pair capabilities with [[Seccomp]], [[AppArmor]] or [[SELinux]], and [[Linux-Namespaces]] for meaningful containment.

## Summary

Capabilities turn root's single privilege switch into a set of fine-grained flags held in five per-thread bitmasks. The kernel checks the effective set, the permitted set bounds it, the inheritable and ambient sets carry it across program execution, and the bounding set prevents escalation. File capabilities stored in an extended attribute grant privileges at execution time, which makes them both useful and dangerous. Inspect processes with `/proc/1234/status` and `capsh --print`, inspect files with `getcap -r`, change them with `setcap`, and limit services with systemd's `CapabilityBoundingSet` and `NoNewPrivileges`. Always verify that the remaining set is the minimum the application needs.

## Worked example: reduce a daemon to its minimum set

A disciplined reduction follows a repeatable loop on a lab VM.

Start with the running process and record its current state:

```bash
PID=$(pgrep -n labdaemon)
grep -E '^(Uid|CapEff|CapBnd|NoNewPrivs):' /proc/$PID/status
capsh --decode=$(awk '/^CapEff:/ {print $2}' /proc/$PID/status)
```

Purpose: decode the effective bitmask into readable capability names. This establishes what the daemon actually holds rather than what its unit file claims.

Next, launch it with an empty bounding set in a transient unit and watch the journal:

```bash
sudo systemd-run --unit=labmin --property=NoNewPrivileges=yes \
  --property=CapabilityBoundingSet= /usr/local/bin/labdaemon
sudo journalctl -u labmin -n 40
```

Any denied operation points to a capability that must be added back, one at a time. After each addition, restart and re-check. The final unit should list only the required capabilities.

### Verify file capability hygiene

```bash
getcap -r /usr /opt /srv 2>/dev/null | sort > /tmp/caps-before.txt
find /usr /opt /srv -type f -perm -002 -print 2>/dev/null | head -n 20
```

The first command inventories binaries holding capabilities. The second finds world-writable files in the same trees, which are dangerous locations for capability-bearing executables. Compare against a baseline after every package update.

> [!tip]+ Prefer ambient capabilities to file capabilities
> An ambient capability set on a service unit grants the privilege to that service only. A file capability stored on a binary grants it to anyone who can execute that binary, which is a broader grant.

## References

- [Linux capabilities man page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [capsh man page](https://man7.org/linux/man-pages/man1/capsh.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [getcap and setcap man page](https://man7.org/linux/man-pages/man8/getcap.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel capabilities documentation](https://docs.kernel.org/security/credentials.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [systemd.exec man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — systemd project, current. Accessed 2026-11-25.
- [Docker security documentation](https://docs.docker.com/engine/security/) — Docker, current. Accessed 2026-11-25.
- [Kubernetes Pod security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) — Kubernetes, current. Accessed 2026-11-25.
- [NIST SP 800-53 AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST, 2020. Accessed 2026-11-25.
