---
title: Kernel Hardening
aliases:
  - Linux kernel hardening
  - sysctl hardening
tags:
  - linux
  - security
  - hardening
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Hardening

> [!info]+ Key idea
> Kernel hardening means changing kernel behaviour to reduce the attack surface and make exploitation harder, mostly through sysctl settings, boot parameters, and module policy. Every setting is a trade-off: disabling unprivileged user namespaces blocks a class of container escapes but also breaks tools that rely on them, so measure the workload before applying a baseline.

## Fundamentals: what can be hardened

The Linux kernel exposes thousands of tunable parameters through the `/proc/sys` virtual filesystem. These parameters control everything from memory management to network behaviour. Hardening selects values that reduce dangerous behaviour.

Hardening operates at three levels:

- Runtime settings via sysctl, which take effect immediately and can be made persistent through files in `/etc/sysctl.d/`.
- Boot parameters passed to the kernel by the bootloader, which require a reboot and control features that cannot be changed later, such as CPU mitigations and slab allocator behaviour.
- Build and module policy, including signed module enforcement, disabling module loading entirely, and kernel lockdown mode tied to [[Secure-Boot-Linux]].

It is useful to separate exploit mitigations from attack-surface reduction. Address space layout randomisation, described in [[ASLR-Linux]], makes memory corruption harder to exploit but does not remove the bug. Disabling unprivileged user namespaces or blocking BPF loading removes functionality that attackers might abuse. Both approaches are valuable, but they answer different questions.

> [!important+] No single sysctl makes a system secure
> Kernel hardening complements [[Linux-Capabilities]], [[SELinux]] or [[AppArmor]], [[Seccomp]], and a correct firewall. A hardened kernel with a weak password policy is still easy to compromise.

## Technical internals: sysctl mechanics

### How sysctl works

The `sysctl` command reads and writes kernel parameters exposed under `/proc/sys`. Dots in parameter names map to directories: `kernel.randomize_va_space` corresponds to `/proc/sys/kernel/randomize_va_space`.

Read a value:

```bash
sysctl kernel.randomize_va_space
cat /proc/sys/kernel/randomize_va_space
```

Write a value temporarily:

```bash
sudo sysctl -w kernel.kptr_restrict=2
```

Make it persistent:

```bash
sudo tee /etc/sysctl.d/99-lab-hardening.conf > /dev/null <<'EOF'
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
EOF
sudo sysctl --system
```

`sysctl --system` loads settings from all system configuration files in order. The file with the highest lexical number generally wins, so use a high number deliberately. Verify with `sysctl kernel.kptr_restrict` after applying.

### The configuration path

```mermaid
flowchart TD
    A["Files in /etc/sysctl.d"] --> B["systemd-sysctl at boot"]
    B --> C["Values written to /proc/sys"]
    C --> D["Kernel enforces new behaviour"]
    E["Bootloader command line"] --> F["Kernel startup parsing"]
    F --> D
    G["Runtime sysctl -w"] --> C
    H["Reboot without persistent file"] --> I["Runtime changes are lost"]
```

The diagram shows why a value can differ between a running system and a reboot. Runtime writes do not persist. Boot parameters cannot be changed with sysctl. Persistent hardening requires both the right file and, for boot-only options, the right bootloader configuration.

### High-value memory and debugging settings

- `kernel.randomize_va_space=2` enables full ASLR for stacks, libraries, and heap. Value 1 gives partial randomisation; 0 disables it. See [[ASLR-Linux]].
- `kernel.kptr_restrict=2` hides kernel symbol addresses from unprivileged users, making kernel exploit development harder.
- `kernel.dmesg_restrict=1` restricts the kernel ring buffer to privileged users, preventing information leaks through `dmesg`.
- `kernel.yama.ptrace_scope=1` limits `ptrace` to descendant processes; `2` restricts it to root only. Present when the Yama LSM is active.
- `fs.suid_dumpable=0` prevents core dumps of setuid programs, which could contain sensitive memory.
- `vm.unprivileged_userfaultfd=0` blocks unprivileged use of `userfaultfd`, which has been used in exploit chains.
- `dev.tty.ldisc_autoload=0` stops unprivileged loading of line disciplines, reducing kernel attack surface.

### Filesystem settings

- `fs.protected_symlinks=1` blocks following symlinks in world-writable sticky directories when the owner does not match.
- `fs.protected_hardlinks=1` blocks hard links to files the user does not own in certain conditions.
- `fs.protected_fifos=2` and `fs.protected_regular=2` restrict creation of FIFOs and regular files in world-writable directories to the directory owner.
- `fs.binfmt_misc.status` is not a hardening switch; do not confuse it with these protections.

These settings defend against classic temporary-file attacks in directories such as `/tmp`.

### Network settings

- `net.ipv4.conf.all.rp_filter=1` enables strict reverse path filtering, dropping packets whose source address is not reachable through the arrival interface. Value 2 is looser and often safer on asymmetric routing.
- `net.ipv4.conf.all.accept_source_route=0` ignores source-routed packets.
- `net.ipv4.conf.all.accept_redirects=0` and `net.ipv6.conf.all.accept_redirects=0` ignore ICMP redirects that could alter routing.
- `net.ipv4.conf.all.send_redirects=0` stops the host sending redirects when it is not a router.
- `net.ipv4.conf.all.log_martians=1` logs packets with impossible addresses.
- `net.ipv4.tcp_syncookies=1` enables SYN cookies against SYN floods.
- `net.ipv4.icmp_echo_ignore_broadcasts=1` blocks smurf-style amplification.
- `net.ipv6.conf.all.accept_ra=0` disables router advertisements on hosts that do not need them.

On routers and hosts with asymmetric routing, strict reverse path filtering and disabled redirects can break connectivity. Test before deployment.

### Attack-surface settings

- `kernel.unprivileged_bpf_disabled=1` prevents unprivileged users from loading BPF programs. Some distributions ship this as the default.
- `kernel.unprivileged_userns_clone=0` disables unprivileged user namespace creation where the distribution provides this parameter. Ubuntu has used it; mainline kernels may not expose it.
- `kernel.kexec_load_disabled=1` prevents loading another kernel at runtime, which can be used to bypass kernel integrity checks.
- `kernel.modules_disabled=1` permanently disables module loading until reboot. Apply only on systems with all needed modules built in or already loaded.
- `kernel.sysrq=0` disables the magic SysRq keys, which can allow local reboots and other actions from the console.
- `kernel.io_uring_disabled=2` disables io_uring for unprivileged users on kernels that expose this parameter. Check availability before relying on it.

> [!warning]+ Verify parameter availability
> Kernel parameters vary by version, distribution, and configuration. `sysctl -a | grep kernel.kptr_restrict` is the authoritative check. A parameter that does not exist produces `sysctl: cannot stat /proc/sys/...` and must not be treated as successfully applied.

## Security analysis: trade-offs and failure scenarios

Every hardening setting has a cost. A compact summary follows.

| Setting | Security benefit | Operational cost |
|---|---|---|
| `kernel.randomize_va_space=2` | Harder memory exploitation | Almost none |
| `kernel.kptr_restrict=2` | Hides kernel addresses | Breaks some debugging and profiling tools |
| `kernel.dmesg_restrict=1` | Reduces information leaks | Non-root troubleshooting needs root help |
| `kernel.yama.ptrace_scope=2` | Blocks process injection | Debuggers and some crash handlers stop working |
| `fs.protected_symlinks=1` | Blocks temp file attacks | Rare legacy applications may fail |
| `net.ipv4.conf.all.rp_filter=1` | Spoofing defence | Breaks asymmetric routing |
| `kernel.unprivileged_bpf_disabled=1` | Reduces BPF attack surface | Blocks unprivileged tracing tools |
| `kernel.unprivileged_userns_clone=0` | Reduces container escape surface | Breaks unprivileged container runtimes |
| `kernel.modules_disabled=1` | Blocks malicious module loading | Cannot load drivers until reboot |
| `kernel.io_uring_disabled=2` | Removes a complex syscall surface | Breaks applications using io_uring |

Failure scenarios and detection:

Scenario one: sysctl drift. A parameter is changed at runtime and not restored. Detection uses `sysctl kernel.kptr_restrict` compared with a baseline; audit watch on `/proc/sys` records writes. Remediation re-applies `sysctl --system` and identifies the process that changed it.

Scenario two: a parameter does not exist on the running kernel. Detection uses `sysctl -a | grep`. Remediation removes the line from the config file to avoid a false sense of security.

Scenario three: a boot parameter is dropped by a bootloader update. Detection uses `cat /proc/cmdline`. Remediation restores the bootloader configuration and rebuilds the initramfs where needed.

Scenario four: module loading remains enabled on a high-assurance host. Detection uses `sysctl kernel.modules_disabled` and `lsmod`. Remediation sets the parameter only after confirming all required modules are loaded.

Scenario five: hardening breaks an application. Detection uses `journalctl -k`, `dmesg`, and application logs showing permission failures. Remediation narrows the setting for that workload rather than disabling the entire baseline.

> [!warning]+ Authorized practice only
> Test hardening baselines in a disposable virtual machine with a snapshot. Do not apply `kernel.modules_disabled=1` or strict reverse path filtering to a production host without a tested rollback plan. Use synthetic workloads, not live user data.

## Practical: apply and verify hardening

Commands assume Ubuntu 24.04 and note where behaviour differs on Fedora or RHEL 9.

### Inventory current settings

```bash
sysctl -a | grep -E '^(kernel\.|fs\.|net\.ipv4\.conf\.all|vm\.)' | sort > /tmp/sysctl-before.txt
wc -l /tmp/sysctl-before.txt
```

This creates a baseline. Compare it later with `diff -u` to detect drift.

### Apply selected settings temporarily

```bash
sudo sysctl -w kernel.kptr_restrict=2
sudo sysctl -w kernel.dmesg_restrict=1
sudo sysctl -w fs.protected_symlinks=1
sudo sysctl -w fs.protected_hardlinks=1
sudo sysctl -w net.ipv4.conf.all.rp_filter=1
sudo sysctl -w net.ipv4.tcp_syncookies=1
sudo sysctl -w kernel.unprivileged_bpf_disabled=1
```

Purpose: test each setting in isolation. Verify each immediately with `sysctl kernel.kptr_restrict`. If a service breaks, revert with `sudo sysctl -w kernel.kptr_restrict=1`.

### Persist the validated baseline

```bash
sudo tee /etc/sysctl.d/99-lab-hardening.conf > /dev/null <<'EOF'
kernel.randomize_va_space = 2
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.yama.ptrace_scope = 1
fs.suid_dumpable = 0
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
fs.protected_fifos = 2
fs.protected_regular = 2
vm.unprivileged_userfaultfd = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
kernel.unprivileged_bpf_disabled = 1
EOF
sudo sysctl --system
sysctl kernel.kptr_restrict fs.protected_symlinks net.ipv4.tcp_syncookies
```

Some parameters such as `kernel.yama.ptrace_scope` and `vm.unprivileged_userfaultfd` may be absent on certain kernels. Check with `sysctl -a` first and omit unavailable entries.

### Verify information leaks are closed

```bash
dmesg | head -n 5
cat /proc/kallsyms | head -n 5
```

With `kernel.dmesg_restrict=1`, an unprivileged user receives an operation-not-permitted error from `dmesg`. With `kernel.kptr_restrict=2`, unprivileged reads of `/proc/kallsyms` show zeros instead of real addresses. Run these from an ordinary user shell to confirm.

### Check boot parameters

```bash
cat /proc/cmdline
```

Typical hardening parameters include `mitigations=auto`, `init_on_alloc=1`, `init_on_free=1`, `slab_nomerge`, `pti=on`, `vsyscall=none`, and `module.sig_enforce=1`. These require bootloader changes and a reboot. Verify presence in `/proc/cmdline` after reboot rather than assuming.

### Detect runtime changes

```bash
sudo auditctl -w /proc/sys -p wa -k kernel_tuning
sudo ausearch -k kernel_tuning -i
```

This watches writes to sysctl files. Any change outside a planned maintenance window deserves investigation.

> [!tip]+ Build a baseline, then diff
> Save `sysctl -a` output after a known-good state. A weekly `diff` against the baseline catches both malicious changes and configuration drift caused by package upgrades.

## Advanced: kernel lockdown and signed modules

Kernel lockdown, enabled through [[Secure-Boot-Linux]] with `lockdown=integrity` or `lockdown=confidentiality`, restricts even root from certain operations such as writing to `/dev/mem`, loading unsigned modules, and using kexec on a different kernel. Check the state with:

```bash
cat /sys/kernel/security/lockdown
```

Module signature enforcement can be set with `module.sig_enforce=1` at boot. Combined with Secure Boot, this prevents loading unsigned kernel code. The trade-off is that out-of-tree drivers must be signed with a trusted key.

Distribution defaults differ. Ubuntu enables many of these protections when Secure Boot is active; Fedora enforces signed modules under Secure Boot. A VM without Secure Boot often has weaker defaults even when the same sysctl values are present.

### Performance

Most sysctl hardening has negligible cost. Full ASLR and pointer restriction have essentially no runtime overhead. SYN cookies matter only under flood conditions. Strict reverse path filtering adds a routing lookup per packet. `init_on_alloc` and `init_on_free` add memory clearing cost, typically a few percent depending on workload, which is why some distributions enable only one.

## Summary

Kernel hardening uses sysctl parameters, boot parameters, and module policy to reduce attack surface and exploitation success. Focus on memory protections such as ASLR and kernel pointer restriction, filesystem protections against symlink and hardlink attacks, and network settings against spoofing and redirects. Persist validated values in `/etc/sysctl.d/` with `sysctl --system`, verify with `sysctl` and `/proc/cmdline`, and watch `/proc/sys` with audit. Treat every setting as a trade-off: test in a lab, keep a baseline, and remove parameters that your kernel does not expose.

## Worked example: build and validate a baseline

A baseline should be built incrementally on a lab host that runs the same workload as production.

Step one, capture the starting state:

```bash
sysctl -a 2>/dev/null | sort > /tmp/baseline-before.txt
cat /proc/cmdline > /tmp/cmdline-before.txt
```

Step two, test candidate settings temporarily and record any breakage:

```bash
for p in \
  'kernel.kptr_restrict=2' \
  'kernel.dmesg_restrict=1' \
  'fs.protected_symlinks=1' \
  'net.ipv4.conf.all.rp_filter=1'; do
  sudo sysctl -w "$p"
done
```

Step three, exercise the application and review the kernel log:

```bash
sudo journalctl -k --since '5 minutes ago' | grep -i -E 'denied|error|drop'
```

Step four, persist only the settings that survived testing and compare after reboot:

```bash
sysctl -a 2>/dev/null | sort > /tmp/baseline-after.txt
diff -u /tmp/baseline-before.txt /tmp/baseline-after.txt
```

Purpose: produce a reviewable change set. A diff full of unexpected parameters usually means another package or service adjusted settings, which should be understood before sign-off.

### Validate information restrictions from an unprivileged shell

```bash
su - nobody -s /bin/sh -c 'dmesg | head -n 2; cat /proc/kallsyms | head -n 2'
```

Expected result: permission denied for `dmesg` and zeroed addresses in `/proc/kallsyms`. If real addresses appear, kernel pointer restriction is not effective for that user.

## Troubleshooting hardening changes

An application starts failing after a baseline is applied. Identify the specific parameter with `journalctl -k` and application logs. Common culprits are `kernel.yama.ptrace_scope=2`, which breaks debuggers and crash handlers, and `net.ipv4.conf.all.rp_filter=1`, which breaks asymmetric routing.

A parameter silently reverts. Check for a later file in `/etc/sysctl.d/` or a service that sets its own values. `systemd-sysctl` loads files in lexical order, so a high-numbered file wins.

A parameter cannot be written. Some values are read-only after boot, such as `kernel.modules_disabled` once set, and some do not exist on the running kernel. Confirm with `sysctl -a | grep`.

Boot parameters do not appear. Edit the correct bootloader configuration, rebuild the initramfs where required, and verify with `cat /proc/cmdline` after reboot. Never assume a bootloader change took effect without this check.

> [!note]+ Distribution differences
> Ubuntu applies a substantial set of kernel hardening defaults when Secure Boot is active and exposes `kernel.unprivileged_userns_clone` on some releases. Fedora uses SELinux, signed modules, and different default sysctl values. Use `sysctl -a` on each host instead of copying a single baseline everywhere.

## Comparison of hardening layers

| Layer | Example control | Persistence | Reboot needed |
|---|---|---|---|
| sysctl | `kernel.kptr_restrict=2` | `/etc/sysctl.d/` | No |
| Boot parameter | `init_on_alloc=1` | Bootloader configuration | Yes |
| Module policy | `module.sig_enforce=1` | Boot parameter | Yes |
| LSM | SELinux or AppArmor policy | Policy files | Usually no |
| Seccomp | `SystemCallFilter=` | Service unit | Service restart |

Runtime settings are easy to change and easy to drift. Boot settings are sticky and require more planning. A mature hardening programme tracks both in version control.

## References

- [Linux kernel sysctl documentation](https://docs.kernel.org/admin-guide/sysctl/) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [sysctl man page](https://man7.org/linux/man-pages/man8/sysctl.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [kernel sysctl directory](https://www.kernel.org/doc/Documentation/sysctl/) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Red Hat kernel hardening documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/assembly_kernel-hardening) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Ubuntu kernel hardening wiki](https://wiki.ubuntu.com/Security/KernelHardening) — Canonical, current. Accessed 2026-11-25.
- [CIS Distribution Independent Linux Benchmark](https://www.cisecurity.org/benchmark/distribution_independent_linux) — Center for Internet Security, current. Accessed 2026-11-25.
- [Kernel lockdown documentation](https://docs.kernel.org/security/lockdown.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [NIST SP 800-123 Guide to General Server Security](https://csrc.nist.gov/pubs/sp/800/123/final) — NIST, 2008. Accessed 2026-11-25.
