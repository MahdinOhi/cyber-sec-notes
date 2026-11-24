---
title: Control Groups
aliases:
  - cgroups
  - cgroup v2
tags:
  - linux
  - security
  - resource-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Control Groups

> [!info]+ Key idea
> Control groups, shortened to cgroups, are a kernel mechanism that limits, accounts for, and prioritises the CPU, memory, disk I/O, and process count of a set of tasks. [[Linux-Namespaces]] control what a process can see; cgroups control how much of the machine it can use. A compromised service that is out of cgroup limits can exhaust memory or fork bomb the host even if it is perfectly isolated.

## Fundamentals: why resource control is a security control

A Linux host is a shared resource. Without limits, any process can allocate memory until the kernel out-of-memory killer acts, consume all CPU time, saturate disk I/O, or create processes until the process table is full. These are denial-of-service conditions, and they matter in security because an attacker who cannot read data may still be able to deny service to legitimate users.

Cgroups were merged into Linux in 2.6.24. The original implementation, now called cgroup v1, used one hierarchy per controller, which led to inconsistent layouts. Cgroup v2, stabilised around kernel 4.12 and now the default in Ubuntu 24.04 and Fedora, uses a single unified hierarchy. Understanding which version is active is essential because file names and commands differ.

A cgroup is a directory in a virtual filesystem, normally mounted at `/sys/fs/cgroup`. Processes are assigned to cgroups by writing their PID to a file named `cgroup.procs`. Resource limits are set by writing values to controller files such as `memory.max`. Children inherit their parent's cgroup unless moved.

Cgroups provide four capabilities:

- Limiting a resource, for example a memory cap.
- Accounting for usage, for example how much CPU a service consumed.
- Prioritising access, for example giving one service more CPU weight than another.
- Freezing a group of processes, which pauses them without killing them.

> [!important]+ Cgroups limit quantity, not authority
> A cgroup cannot stop a process from reading a file or opening a socket. It limits how much of a resource the process may use. Combine it with namespaces, capabilities, a MAC profile, and seccomp for full containment.

## Technical internals: hierarchies and controllers

### The unified hierarchy

Cgroup v2 arranges all controllers in a single tree. The root is `/sys/fs/cgroup`, and each subdirectory is a cgroup. A process belongs to exactly one cgroup for each controller in v2, because there is only one hierarchy.

Key files at each level include:

- `cgroup.procs` lists the thread-group IDs of member processes. Writing a PID here moves the whole process into the group.
- `cgroup.subtree_control` lists controllers enabled for child groups.
- `cgroup.controllers` lists controllers available at that level.
- `memory.max` sets a hard memory limit in bytes, or `max` for unlimited.
- `memory.current` reports current usage in bytes.
- `memory.events` counts events such as `oom_kill` and `max`.
- `cpu.max` sets a CPU quota and period, in the form `50000 100000` microseconds.
- `cpu.weight` sets relative CPU share from 1 to 10000.
- `io.max` sets read and write bandwidth or IOPS limits per device.
- `pids.max` sets the maximum number of processes or threads in the group.
- `cpuset.cpus` pins the group to a list of CPU cores.

Cgroup v1 uses separate mounts such as `/sys/fs/cgroup/memory` and `/sys/fs/cgroup/cpu`, with different file names such as `memory.limit_in_bytes` and `cpu.cfs_quota_us`. Do not copy v2 commands onto a v1 host.

### Controllers

A controller, also called a resource subsystem, is the kernel component that enforces one kind of limit. Common v2 controllers include:

- `cpu` manages CPU time through quota and weight.
- `cpuacct` is a v1-only accounting controller folded into `cpu` in v2.
- `memory` limits and accounts for anonymous memory and page cache.
- `io` limits block device I/O.
- `pids` limits the number of processes and threads.
- `cpuset` binds tasks to CPUs and NUMA nodes.
- `devices` controls device access, largely superseded by cgroup v2 BPF-based device filtering.
- `freezer` suspends and resumes tasks.
- `rdma`, `hugetlb`, `misc`, and `netcls` cover specialised resources.

### How enforcement works

When a process in a cgroup allocates memory, the memory controller checks usage against `memory.max`. If the limit is reached, allocation fails inside that cgroup and the kernel may invoke the out-of-memory killer targeting a process in the group rather than the whole system. This containment is a major security benefit.

When a process consumes CPU, the scheduler uses `cpu.weight` for proportional sharing and `cpu.max` for a hard ceiling. A quota of `50000 100000` means 50 milliseconds of CPU per 100 millisecond period, equivalent to half of one core.

The `pids` controller prevents fork bombs. When `pids.max` is reached, further `fork` and `clone` calls fail inside that cgroup only.

The decision path for a memory allocation looks like this:

```mermaid
flowchart TD
    A["Process requests memory"] --> B["Kernel identifies process cgroup"]
    B --> C["Memory controller checks memory.current"]
    C --> D{"Is usage below memory.max"}
    D -->|"Yes"| E["Charge allocation and allow"]
    D -->|"No"| F["Trigger reclaim inside cgroup"]
    F --> G{"Did reclaim free enough memory"}
    G -->|"Yes"| E
    G -->|"No"| H["Allocation fails and OOM event is counted"]
```

The diagram shows why memory limits are safer than relying on the global out-of-memory killer. Reclaim and the kill decision are scoped to the group, so an unrelated service keeps running.

### systemd integration

On modern distributions, systemd is the main consumer of cgroups. Every service, scope, and slice maps to a cgroup under `/sys/fs/cgroup/system.slice/` or `/sys/fs/cgroup/user.slice/`. Unit properties such as `MemoryMax=`, `CPUQuota=`, `TasksMax=`, and `IOReadBandwidthMax=` are translated into controller files.

This means the practical way to apply cgroup limits on a server is usually to edit a systemd unit rather than write directly to `/sys/fs/cgroup`, because systemd owns those directories and may overwrite manual changes.

## Security analysis: failure modes and bypasses

Cgroup-related security problems fall into two groups: missing limits and incorrect limits.

Missing limits allow denial of service. A web service with no `MemoryMax` can trigger a host-wide OOM event. A script with no `TasksMax` can fork bomb. Detection uses `systemd-cgtop` and checking unit properties with `systemctl show`. Remediation sets explicit limits on every network-facing service.

Incorrect limits cause service failures. A memory limit below the application's working set leads to repeated OOM kills. A CPU quota that is too low causes timeouts. Detection uses `journalctl -k | grep -i oom` and `systemctl status`. Remediation adjusts the limit after measuring real usage with `systemd-cgtop`.

Privileged bypass is possible when a process holds `CAP_SYS_ADMIN` in the initial user namespace and can move itself between cgroups or modify controller files. Detection uses `capsh --print` and audit rules on `/sys/fs/cgroup`. Remediation removes the capability and restricts write access to cgroup files. In containers, running privileged effectively defeats cgroup containment for a privileged process.

A noisy-neighbour scenario arises when one container or service has no limit and degrades others. Detection uses `systemd-cgtop` sorted by CPU and memory, or `docker stats` for containers. Remediation applies per-service quotas.

> [!warning]+ Authorized practice only
> Test resource limits on a disposable virtual machine with a dummy workload. Do not deliberately fork bomb or exhaust memory on a shared host. Use synthetic workloads and keep a snapshot for recovery. Do not apply limits to production services without measuring their normal usage first.

### Detection engineering

Audit writes to cgroup control files:

```bash
sudo auditctl -w /sys/fs/cgroup -p wa -k cgroup_change
sudo ausearch -k cgroup_change -i
```

Monitor OOM events and limit hits:

```bash
sudo journalctl -k --since today | grep -i -E 'oom|out of memory'
cat /sys/fs/cgroup/memory.events
```

A rising `max` or `oom_kill` counter in a service's cgroup is a strong signal of resource abuse or a misconfigured limit.

## Practical: applying and verifying limits

Commands assume Ubuntu 24.04 with cgroup v2 and systemd. Verify the version first:

```bash
stat -fc %T /sys/fs/cgroup
```

Output of `cgroup2fs` confirms v2. Output of `tmpfs` indicates v1.

### Inspect the hierarchy

```bash
ls /sys/fs/cgroup
systemd-cgtop
```

`systemd-cgtop` shows per-unit CPU, memory, and I/O usage in a live view, similar to `top`. Press `q` to exit.

### Inspect a service's cgroup

```bash
systemctl show nginx.service -p ControlGroup -p MemoryMax -p CPUQuota -p TasksMax
CAT=$(systemctl show nginx.service -p ControlGroup --value)
cat "/sys/fs/cgroup${CAT}/memory.current" 2>/dev/null
```

The first command reports the assigned cgroup path and limits. `ControlGroup` is normally a path such as `/system.slice/nginx.service`. The second reads current memory usage. Reading these files requires no special privilege; writing requires root.

### Apply limits with systemd-run

```bash
sudo systemd-run --unit=lablimit \
  --property=MemoryMax=64M \
  --property=CPUQuota=20% \
  --property=TasksMax=32 \
  /usr/bin/stress-ng --vm 2 --vm-bytes 128M --timeout 60s
```

Purpose: start a transient service under a 64 MiB memory cap, a 20 percent CPU quota, and a maximum of 32 tasks. `stress-ng` is a synthetic workload tool; install it with `sudo apt-get install -y stress-ng` in the lab.

Expected behaviour: the workload fails to allocate 128 MiB because the group is capped at 64 MiB, and the kernel emits an OOM event for that cgroup. Verify with:

```bash
systemctl status lablimit
sudo journalctl -u lablimit -n 30
cat /sys/fs/cgroup/system.slice/lablimit.service/memory.events
cat /sys/fs/cgroup/system.slice/lablimit.service/pids.max
```

Common error: `stress-ng` not installed produces an immediate unit failure. Another common error is writing `20%` into `cpu.max` directly; systemd accepts percentages but the raw cgroup file expects microseconds.

### Make limits persistent for a real service

```bash
sudo systemctl edit nginx.service
```

Add:

```ini
[Service]
MemoryMax=256M
CPUQuota=50%
TasksMax=100
```

Apply and verify:

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx.service
systemctl show nginx.service -p MemoryMax -p CPUQuota -p TasksMax
```

> [!tip]+ Measure before limiting
> Run the service under normal load, record peak memory with `systemd-cgtop` or `memory.peak`, then set a limit with headroom of roughly 20 to 30 percent. A limit set without measurement is a self-inflicted outage.

### Create a cgroup manually for demonstration

This is educational and not recommended for services managed by systemd:

```bash
sudo mkdir /sys/fs/cgroup/labgroup
echo '50000 100000' | sudo tee /sys/fs/cgroup/labgroup/cpu.max
echo 67108864 | sudo tee /sys/fs/cgroup/labgroup/memory.max
echo 16 | sudo tee /sys/fs/cgroup/labgroup/pids.max
echo $$ | sudo tee /sys/fs/cgroup/labgroup/cgroup.procs
cat /sys/fs/cgroup/labgroup/cpu.max
```

The values set half a core, 64 MiB, and 16 tasks. Writing the shell's PID moves the shell into the group. Clean up by moving the shell back with `echo $$ | sudo tee /sys/fs/cgroup/cgroup.procs` and removing the directory with `sudo rmdir /sys/fs/cgroup/labgroup`. Removal fails while processes remain in the group.

## Advanced: containers, BPF, and performance

Container runtimes create a cgroup per container and translate runtime flags such as `--memory=512m` and `--cpus=1` into controller values. Inspect them with `docker inspect` on the host or by reading `/sys/fs/cgroup/system.slice/docker-abc123.scope/memory.max`. Kubernetes maps resource requests and limits to cgroup settings through the kubelet.

Cgroup v2 uses eBPF for device access control, replacing the v1 `devices` controller. This matters for security review: a container that can load BPF programs may influence device filtering. Check `kernel.unprivileged_bpf_disabled` and keep it at `1` on hosts where unprivileged users are not expected to load BPF.

Performance overhead of cgroup accounting is low but measurable under high allocation rates. CPU quota enforcement can introduce latency when a process consumes its full quota within a period, because it is throttled until the next period. Monitor `cpu.stat` entries such as `nr_throttled` and `throttled_usec`.

Automation of inventory is useful:

```bash
for u in $(systemctl list-units --type=service --no-legend | awk '{print $1}'); do
  m=$(systemctl show "$u" -p MemoryMax --value)
  t=$(systemctl show "$u" -p TasksMax --value)
  [ "$m" = "infinity" ] && printf 'NO MEMORY LIMIT: %s\n' "$u"
  [ "$t" = "infinity" ] && printf 'NO TASK LIMIT: %s\n' "$u"
done
```

This loop flags services without explicit limits. It reads state only and is safe on production systems.

## Summary

Control groups limit and account for CPU, memory, I/O, and process counts across a hierarchy of groups. Cgroup v2 uses a unified tree under `/sys/fs/cgroup`, with controller files such as `memory.max`, `cpu.max`, and `pids.max`. Systemd maps unit properties to those files, so `systemd-run` and `systemctl edit` are the practical tools on modern hosts. Missing limits permit denial of service, overly tight limits cause outages, and privileged processes can escape containment. Verify the active version, measure real usage, set explicit limits on network-facing services, and monitor `memory.events` and `cpu.stat` for abuse.

## Worked example: prove a memory limit works

This exercise demonstrates that a cgroup limit is enforced rather than merely configured. Use a disposable VM and a synthetic workload.

Start a transient service under a small limit:

```bash
sudo apt-get install -y stress-ng
sudo systemd-run --unit=labmem \
  --property=MemoryMax=64M \
  --property=TasksMax=16 \
  /usr/bin/stress-ng --vm 1 --vm-bytes 256M --timeout 60s
```

Observe the outcome:

```bash
systemctl status labmem
sudo journalctl -u labmem -n 30
CG=/system.slice/labmem.service
cat "/sys/fs/cgroup${CG}/memory.max"
cat "/sys/fs/cgroup${CG}/memory.current"
cat "/sys/fs/cgroup${CG}/memory.events"
cat "/sys/fs/cgroup${CG}/pids.max"
```

Expected result: `memory.max` shows 67108864, current usage stays below that, and `memory.events` records an `oom_kill` or `max` event. The workload cannot allocate 256 MiB because its group is capped at 64 MiB.

Run a control workload without a limit and compare:

```bash
sudo systemd-run --unit=labnolimit \
  /usr/bin/stress-ng --vm 1 --vm-bytes 64M --timeout 20s
cat /sys/fs/cgroup/system.slice/labnolimit.service/memory.max
```

The second value is typically `max`, meaning unlimited. This contrast makes the effect of the limit clear.

### Measure CPU throttling

```bash
sudo systemd-run --unit=labcpu --property=CPUQuota=10% \
  /usr/bin/stress-ng --cpu 1 --timeout 20s
cat /sys/fs/cgroup/system.slice/labcpu.service/cpu.max
cat /sys/fs/cgroup/system.slice/labcpu.service/cpu.stat
```

A quota of `10000 100000` means one tenth of one core. Rising `nr_throttled` in `cpu.stat` proves the ceiling is active.

## Troubleshooting cgroup limits

A service is killed repeatedly. Check `memory.events` and `journalctl -k` for OOM events. The limit may be below the application's normal working set. Raise it with headroom rather than removing it.

A limit cannot be written. The controller may not be enabled in `cgroup.subtree_control`, or the path may be managed by systemd. Prefer unit properties over direct writes on systemd hosts.

A container ignores host limits. Check the runtime flags and the container's own cgroup path. A container may set its own limits inside a parent cgroup, but it cannot exceed the parent.

Cgroup v1 commands fail on a v2 host. Confirm the version with `stat -fc %T /sys/fs/cgroup` and use the matching file names.

> [!tip]+ Record peak usage before setting a limit
> `memory.peak` reports the highest recorded usage for a cgroup. Sample it under realistic load, then set the limit above that value with a safety margin.

## Comparison of cgroup controllers

| Controller | Setting | Protects against |
|---|---|---|
| memory | `memory.max` | Host-wide out-of-memory events |
| cpu | `cpu.max` | CPU starvation of other services |
| pids | `pids.max` | Fork bombs |
| io | `io.max` | Disk bandwidth saturation |
| cpuset | `cpuset.cpus` | NUMA or core contention |
| freezer | `cgroup.freeze` | Uncooperative processes during maintenance |

Use several controllers together. A memory limit alone does not stop a fork bomb, and a CPU quota does not stop disk saturation.

## References

- [Control groups v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [cgroups man page](https://man7.org/linux/man-pages/man7/cgroups.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd.resource-control man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) — systemd project, current. Accessed 2026-11-25.
- [systemd-run man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html) — systemd project, current. Accessed 2026-11-25.
- [Red Hat understanding control groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/using-cgroups-v2-to-distribute-cpu-and-memory-resources) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Docker resource constraints](https://docs.docker.com/engine/containers/resource_constraints/) — Docker, current. Accessed 2026-11-25.
- [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — Kubernetes, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1499 Endpoint Denial of Service](https://attack.mitre.org/techniques/T1499/) — MITRE, current. Accessed 2026-11-25.
