---
title: Linux Hardening Lab
aliases:
  - Linux Hardening Lab
  - Linux Baseline Hardening Lab
tags:
  - operating-system-security
  - linux-security
  - hardening
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Hardening Lab

> [!info]+ Key idea
>
> Hardening reduces the ways a Linux host can be attacked. This lab applies a small set of reviewed settings to a disposable VM, verifies each one, and shows how to roll changes back, without touching the host.

## Title and Objective

This lab is called Linux Hardening Lab. The objective is to understand the basics of host hardening and to apply a minimal, reversible set of controls in an isolated Ubuntu virtual machine. You will disable unnecessary services, restrict remote root login, set safe sysctl values, limit core dumps, and verify each change. You will record the baseline first so every change can be undone.

The theory behind this lab is in [[Kernel-Hardening-OS]] and [[Service-Hardening-OS]]. See also [[SSH-Hardening-Lab]] and [[Firewall-Configuration-Lab]].

## Difficulty

Intermediate. You should be comfortable with `sudo`, services, and configuration files.

## Learning Outcomes

After you finish this lab you can:

1. Explain what hardening is and why a baseline is required first.
2. Identify and disable a test service that is not needed.
3. Apply safe kernel parameters with `sysctl` and make them persistent.
4. Restrict core dumps and verify the limit.
5. Verify each control and restore the original state.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `hardening-vm` with a snapshot named `hardening-clean`.
- Ability to use `sudo` and edit configuration files.
- The concept notes [[Kernel-Hardening-OS]] and [[CIS-Benchmarks-Linux]].
- Completion of [[Linux-Permissions-Lab]] is helpful.

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `hardening-vm`.
- `systemd` tools: `systemctl`.
- `sysctl`, `ulimit`, and a text editor.
- Optional: `sudo apt install openssh-server` if you want to test the SSH part locally.
- Hypervisor snapshot support.

## Lab Environment

You work inside one Linux VM. Every change is made in the VM only, and the `hardening-clean` snapshot gives a full rollback. You create a baseline report before any change. The VM needs no network access to a real target.

The diagram shows the order of a safe hardening workflow.

```mermaid
flowchart TD
    A["Take a snapshot"] --> B["Record a baseline"]
    B --> C["Apply one control"]
    C --> D["Verify the control"]
    D --> E["Apply the next control"]
    E --> F["Review all changes"]
    F --> G["Restore or document the state"]
```

The rule is one change, then one verification. Skipping either step is how a hardening task breaks a service.

## Initial Configuration

Create a baseline of services, sysctl values, and limits.

```bash
# Purpose: record the starting state for later comparison.
mkdir -p ~/hardening-lab
systemctl list-units --type=service --state=running > ~/hardening-lab/services-before.txt
sysctl -a > ~/hardening-lab/sysctl-before.txt 2>/dev/null
ulimit -a > ~/hardening-lab/ulimit-before.txt

# Purpose: show the most important baseline values.
systemctl list-units --type=service --state=running | head -20
ulimit -c
```

`systemctl list-units` lists running services. `sysctl -a` prints all kernel parameters. `ulimit -a` shows resource limits, and `ulimit -c` shows the core dump size limit. These commands need user privileges to read; installing or stopping services needs `sudo`.

If `sysctl -a` prints permission warnings, redirect them with `2>/dev/null` as shown. If the VM has few services, that is fine; you will install one test service.

## Safety Requirements

> [!warning]+ Reversible changes in a VM only
>
> Work inside `hardening-vm` only. Take the `hardening-clean` snapshot before any change. Do not stop essential services such as `systemd`, `ssh` if you rely on it for console access, or the hypervisor guest tools. Do not apply these settings to the host or a production server. Restore the snapshot if you lose access.

- Change one setting at a time and verify it immediately.
- Keep a console session open while working on remote services.
- Do not paste a large hardening script without reading each line.
- Do not disable a service you cannot identify.

## Step-by-Step Procedure

1. Record the baseline as shown above.
2. Install a small test service such as `vsftpd` or `telnetd` in the VM, then confirm it is running.
3. Stop and disable the test service, then verify it is not running and will not start at boot.
4. Set `net.ipv4.ip_forward=0` and `net.ipv4.conf.all.rp_filter=1` with `sysctl`.
5. Make those two settings persistent in `/etc/sysctl.d/99-lab-hardening.conf` and reload.
6. Set the core dump limit to zero for the current shell with `ulimit -c 0` and verify.
7. Check that password authentication settings for SSH are in a known state, without locking yourself out.
8. Review the file permissions on `/etc/passwd`, `/etc/shadow`, and `/etc/sudoers.d`.
9. Compare the final state with the baseline and list every difference.
10. Restore the snapshot or undo each change during cleanup.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `systemctl list-units --type=service --state=running` | List active services | `--type` and `--state` filter | User | A table of loaded active services |
| `sudo systemctl stop SERVICE` | Stop a service now | `stop` stops the unit | root | No output; `Unit not found` for a wrong name |
| `sudo systemctl disable SERVICE` | Prevent a service at boot | `disable` removes enablement | root | A line about removed symlinks |
| `sudo sysctl -w net.ipv4.ip_forward=0` | Change a kernel parameter now | `-w` writes a value | root | `net.ipv4.ip_forward = 0` |
| `sysctl net.ipv4.conf.all.rp_filter` | Read one parameter | None | User | `net.ipv4.conf.all.rp_filter = 1` |
| `sudo sysctl --system` | Reload all sysctl configuration files | `--system` applies files in order | root | Lines for each value applied |
| `ulimit -c 0` | Disable core dumps for this shell | `-c` sets core file size | User | No output; `ulimit -c` then prints 0 |
| `stat -c '%a %U %G %n' /etc/shadow` | Check shadow file permissions | `-c` selects the format | User | `640 root shadow` on Ubuntu |
| `diff FILE1 FILE2` | Show differences between files | None | User | Lines prefixed with `<` and `>` |

A small script applies two sysctl values and verifies them. Save it as `~/hardening-lab/apply-sysctl.sh`.

```bash
#!/bin/bash
# Purpose: apply and verify two conservative sysctl settings.
# Authorized lab use only, inside hardening-vm.
set -euo pipefail
sudo sysctl -w net.ipv4.ip_forward=0
sudo sysctl -w net.ipv4.conf.all.rp_filter=1
echo "Verification:"
sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter
```

Run it with `bash ~/hardening-lab/apply-sysctl.sh`. The first parameter disables IP forwarding, which a host that is not a router should not do. The second enables reverse path filtering, which drops packets with an implausible source address.

## Expected Output

Illustrative `ulimit -c` before and after:

```text
unlimited
0
```

Illustrative `sysctl` verification:

```text
net.ipv4.ip_forward = 0
net.ipv4.conf.all.rp_filter = 1
```

Illustrative service state after disabling the test service:

```text
vsftpd.service - Load: disabled - Active: inactive (dead)
```

Illustrative file permissions:

```text
640 root shadow /etc/shadow
644 root root /etc/passwd
```

Values are illustrative. Your VM may already have some settings applied, which is a valid result to record.

## Technical Explanation

Hardening is the practice of reducing attack surface. Every running service, open port, and permissive setting is a possible path for an attacker. A baseline is a recorded snapshot of the current state. Without it you cannot tell what you changed or whether a change had an unintended effect.

Disabling an unneeded service removes a whole class of risk. A service that is not running cannot be exploited, and a service that is disabled cannot start after a reboot. `systemctl stop` changes the running state, while `systemctl disable` changes the boot configuration. Both are needed for a lasting change.

Sysctl values control kernel behaviour at runtime. Reverse path filtering drops a packet whose source address would not be reachable through the interface it arrived on, which reduces spoofing. IP forwarding should be off on a host that is not a router, because a compromised host could otherwise be used to pass traffic through the network. Values written with `sysctl -w` are lost at reboot, so a file under `/etc/sysctl.d` makes them persistent.

Core dumps are memory images written when a program crashes. They can contain passwords and other secrets, so a hardening baseline usually disables them or restricts their location with `ulimit -c` or a systemd limit.

## Security Analysis

Hardening implements defence in depth. No single setting stops every attack, but a series of small controls reduces the chances that one mistake leads to a full compromise. A minimal attack surface also makes monitoring easier, because fewer events are generated.

The main risk in hardening is breaking a needed service. Disabling the wrong service or setting a restrictive sysctl value on a router can cause an outage. This is why a snapshot, a baseline, and one-change-at-a-time verification are part of the method, not optional extras.

Auditing compares the host against a benchmark such as the CIS Benchmarks for Linux. Each recommendation has a rationale and a check command. Not every recommendation fits every host, so document exceptions. Automated tools such as Lynis and OpenSCAP help; see [[Lynis-Audit-Lab]].

Detection of hardening drift uses configuration management and file integrity monitoring. A sysctl value that returns to its old setting or a service that becomes enabled again deserves investigation. Limitations include the fact that hardening cannot fix a vulnerable application that must remain running, and that a benchmark is a baseline rather than a guarantee of security.

## Verification

- The test service is inactive and disabled after the change.
- `sysctl net.ipv4.ip_forward` and `sysctl net.ipv4.conf.all.rp_filter` return the intended values.
- After a reboot inside the VM, the same values persist from `/etc/sysctl.d/99-lab-hardening.conf`.
- `ulimit -c` returns 0 in the shell where it was set.
- `diff` between the before and after files shows only the changes you intended.
- File permissions on `/etc/passwd` and `/etc/shadow` match the baseline.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `systemctl stop` reports unit not found | Service name is wrong | List units and copy the exact name |
| The service starts again after reboot | Only stopped, not disabled | Run `sudo systemctl disable SERVICE` |
| Sysctl value returns after reboot | Value not written to a configuration file | Add it to `/etc/sysctl.d/99-lab-hardening.conf` and reload |
| `sysctl -w` reports permission denied | Missing root privileges | Prefix with `sudo` inside the VM |
| IP connectivity changes after rp_filter | The VM has multiple interfaces or routes | Note the interaction and restore the snapshot; this is why the lab is isolated |
| `ulimit -c 0` does not persist | The limit applies only to the current shell | Configure a systemd or PAM limit for a lasting change |

## Cleanup

1. Re-enable the test service if you want to return to the baseline, or leave it disabled if the snapshot will be restored.
2. Remove `/etc/sysctl.d/99-lab-hardening.conf` with `sudo rm -f` and reload with `sudo sysctl --system`.
3. Restore the original ulimit with `ulimit -c unlimited` in the shell.
4. Delete the baseline files and script with `rm -rf ~/hardening-lab`.
5. Shut down `hardening-vm` and restore the `hardening-clean` snapshot.

## Review Questions

1. Why must you record a baseline before hardening?
2. What is the difference between stopping and disabling a service?
3. Why is a sysctl value written with `-w` not persistent?
4. Why are core dumps restricted in a hardening baseline?
5. Give one example of hardening causing an unintended problem and how to avoid it.

## References

- [Kernel hardening — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/), current. Accessed 2026-11-25.
- [sysctl(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/sysctl.8.html), current. Accessed 2026-11-25.
- [systemctl(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/systemctl.1.html), current. Accessed 2026-11-25.
- [CIS Benchmarks — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5 — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
- [Ubuntu Server Documentation: system configuration — Canonical](https://documentation.ubuntu.com/server/), current. Accessed 2026-11-25.
