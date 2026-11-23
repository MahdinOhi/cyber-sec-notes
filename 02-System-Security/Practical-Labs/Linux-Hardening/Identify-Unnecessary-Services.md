---
title: Identify Unnecessary Services
aliases:
  - Linux Service Audit
  - Unnecessary Daemon Discovery
  - Listening Port Review
tags:
  - system-security
  - linux-hardening
  - services
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Identify Unnecessary Services

> [!info]+ Key idea
>
> Every running service is a possible way into a system, so reducing the number of active services is one of the most effective hardening steps. This lab teaches you to inventory running services and listening ports, decide which ones are unnecessary, and disable a selected service safely.

## Lab Title

Identify and Reduce Unnecessary Services on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to list running services with `systemctl`, list listening TCP and UDP sockets with `ss`, map a port to the process that owns it, decide whether a service is required, stop and disable a chosen unnecessary service, and verify the change. You will not remove packages; the aim is to reduce the active attack surface while keeping the change reversible.

## Difficulty Level

Intermediate. You need to read service state and socket output, and you must make a careful decision before disabling anything.

## Required Knowledge

A service (also called a daemon) is a background program that runs without a user sitting at a keyboard, often providing a network function such as a web server or file share. A socket is an endpoint for network communication, described by a protocol (TCP or UDP), an address, and a port number. A service that listens on all interfaces (`0.0.0.0` or `*`) is reachable from any network that can route to the host, which is why unnecessary listeners matter. The systemd service manager controls most services on modern Ubuntu; read [[Service-Management]] and [[Unnecessary-Services]] for the theory, and [[Attack-Surface-Reduction]] for why each removed service reduces risk.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network, snapshot named `pre-service-audit`.
- A terminal with `systemctl`, `ss`, `lsof`, and `sudo` available. Install `lsof` if missing with `sudo apt install lsof`.
- The dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Ubuntu VM on `192.168.56.0/24`. The host-only adapter has no route to the internet or your real LAN. Take the snapshot before you touch any service state. All decisions and changes stay inside this VM; never apply a service-disabling command to a machine you do not own.

## Network and System Architecture

The diagram shows the VM with several example listeners. Only the SSH service is genuinely required for remote administration in this lab; the others are candidates for disabling.

```mermaid
flowchart TD
    HOST["Workstation (192.168.56.1)"]
    SWITCH["Host-only switch (192.168.56.0/24)"]
    VM["Ubuntu 24.04 LTS VM (192.168.56.10)"]
    SSH["sshd :22 (required)"]
    RPC["rpcbind :111 (candidate)"]
    AVAHI["avahi-daemon :5353 (candidate)"]
    SNAP["Snapshot: pre-service-audit"]
    HOST --- SWITCH
    SWITCH --- VM
    VM --- SSH
    VM --- RPC
    VM --- AVAHI
    VM --- SNAP
```

The candidate services are common defaults that many labs install. They are examples; your VM may differ, so treat the diagram as illustrative and use the commands to discover the real state.

## Safety Requirements

Disabling the wrong service can cut your own access or break the VM. Never disable `sshd` while connected remotely, and never stop core systemd units such as `systemd-journald`, `dbus`, or `NetworkManager`. Take the snapshot first, keep one console window open, and disable only a service you have identified and understood. Because a wrong choice can interrupt management access, the recovery path is the VM console followed by a snapshot restore.

## Initial System State

Start with a clean snapshot. Install two harmless practice services so there are realistic candidates to examine (skip if already present):

```bash
sudo apt update
sudo apt install -y rpcbind avahi-daemon
```

Purpose: `apt install` adds packages and starts their services automatically on Ubuntu. `sudo` is required for package changes. Verification: `systemctl status rpcbind --no-pager` should report it as active. These packages are only for practice on the isolated VM.

## Step-by-Step Procedure

1. List all active services and note their state with `systemctl`.
2. List all installed service unit files to see what could run at boot.
3. List listening sockets with `ss` and identify the owning process for each.
4. Cross-reference each listener with a service name and decide if it is required.
5. Inspect one candidate service in detail with `systemctl status`.
6. Stop the candidate service for the current session and observe the change.
7. Disable it so it does not start at next boot.
8. Verify it is no longer listening and no longer enabled.
9. Record the before-and-after state in a findings file.

## Commands and Scripts

```bash
# Purpose: list active services currently loaded by systemd.
systemctl list-units --type=service --state=running
```

`list-units` shows units systemd currently knows about, `--type=service` limits to services, and `--state=running` shows only those active. Each line includes the unit name, load/active/sub states, and a description. No `sudo` is required to read state.

```bash
# Purpose: list all installed service units and whether they start at boot.
systemctl list-unit-files --type=service
```

This shows every service unit file and its preset state (`enabled`, `disabled`, `masked`, or `static`). `enabled` means it will start at boot; `disabled` means it will not. This is a planning view, distinct from what is running now.

```bash
# Purpose: list listening TCP and UDP sockets with process names.
sudo ss -tulpen
```

The flags are: `-t` TCP, `-u` UDP, `-l` listening sockets only, `-p` show the owning process, `-e` extended information, and `-n` show numeric ports instead of resolving names. `sudo` is needed to see process details for sockets owned by other users. The `Local Address:Port` column tells you whether a service listens on all interfaces (`0.0.0.0:22` or `*:22`) or only on loopback (`127.0.0.1`).

```bash
# Purpose: map a specific port to its owning process.
sudo lsof -i :111
# Example output on Ubuntu 24.04 (illustrative):
# COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
# rpcbind  612 rpc   4u  IPv4  12345      0t0  TCP *:111 (LISTEN)
```

`-i :111` filters for the given port. The COMMAND and PID columns identify the process. Illustrative output only; your PID and port state will differ.

```bash
# Purpose: stop and then disable a chosen unnecessary service.
sudo systemctl stop rpcbind
sudo systemctl disable rpcbind
```

`stop` ends the running instance immediately but does not affect future boots. `disable` removes the boot-time enablement but does not stop a currently running instance. Doing both is the normal pattern for removing a service from a host. Warning: confirm the service name and that nobody needs it before running these; on your isolated VM this is safe.

```bash
# Purpose: verify the service is stopped and will not start at boot.
systemctl is-active rpcbind
systemctl is-enabled rpcbind
sudo ss -tulpen | grep ':111'
```

`is-active` should report `inactive`, `is-enabled` should report `disabled`, and the `ss` pipeline should produce no line for port 111. The `grep` acts as a verification filter; no output means the listener is gone.

## Expected Output

Initially you should see `sshd` listening on port 22, `rpcbind` on port 111, and `avahi-daemon` using UDP port 5353. After stopping and disabling `rpcbind`, the `is-active` command reports `inactive`, `is-enabled` reports `disabled`, and the port 111 listener disappears from `ss`. Other services remain unchanged. Because distributions enable different defaults, use your own observed output as the source of truth; the values above are illustrative examples, not captured results.

## Technical Explanation

systemd starts services as units and tracks two independent properties: whether a unit is active now and whether it is enabled for boot. Confusing these two is a common mistake. A service can be running but disabled, or enabled but not yet started. Hardening requires addressing both, which is why the lab uses `stop` and `disable` together. A third state, `masked`, is stronger than disabled: a masked unit cannot be started even manually, which is useful for services that must never run.

The `ss` command reads socket information directly from the kernel through the netlink interface, so it reflects the true network state rather than what a configuration file claims. The `-p` flag links a socket to a process ID, which lets you answer the critical question: which program owns this open port? A service listening on `0.0.0.0` is exposed on every interface, while one bound to `127.0.0.1` can only be reached from the host itself. An unnecessary listener on all interfaces is a direct attack surface because any reachable host can attempt to connect and exploit it.

Deciding whether a service is unnecessary requires judgment. `rpcbind` supports older network file sharing protocols and is rarely needed on a standalone host; `avahi-daemon` provides local network discovery and is often unnecessary on a server. SSH, by contrast, is your management channel and must be kept. The correct approach is to inventory, understand the role of each service, test removal in a lab, and only then apply the change to production through a documented baseline. This is the heart of [[Attack-Surface-Reduction]] and is expanded in [[Service-Management]].

## Verification Procedure

After reboot, the disabled service should stay gone. Reboot within the VM only if convenient, then run:

```bash
systemctl is-active rpcbind
systemctl is-enabled rpcbind
sudo ss -tulpen | grep -E ':111|:5353'
```

The first two commands must still report `inactive` and `disabled` after reboot. The third shows whether any example listener remains; port 5353 may still appear if you did not disable `avahi-daemon`, which is acceptable and should be recorded. Also confirm SSH still works with `systemctl is-active ssh` so you know your management path survived.

## Common Errors

- Disabling `ssh` and losing remote access; keep a console open and restore the snapshot if this happens.
- Using only `stop` and expecting the service to stay gone after reboot; you must also `disable`.
- Reading `list-unit-files` and assuming all listed services are running; it lists installed units, not active ones.
- Forgetting `sudo` with `ss -p`, which hides process names and makes mapping impossible.

## Troubleshooting

If a service restarts after you stop it, another unit or a socket activation trigger may be starting it; check `systemctl status <service>` for the trigger and use `systemctl mask <service>` with care after confirming it is truly unnecessary. If SSH stops responding, use the hypervisor console (not a new SSH session) to sign in, then `sudo systemctl enable --now ssh` or restore the `pre-service-audit` snapshot. If `ss` shows an unfamiliar port, search with `sudo lsof -i :<port>` before making any decision.

## Security Observations

Every network listener is a possible entry point and a possible source of information leakage through version banners. Removing unused services reduces the number of components an attacker can target, which also reduces patching burden and log noise. The practice here is deliberately conservative: one service, verified. In production you would compare the running set against an approved baseline and alert on drift, a process described in [[Configuration-Drift]] and [[Security-Baseline-Validation]]. Note that disabling a service does not uninstall its files, so the software can still contain vulnerabilities; package removal is a separate, more destructive decision.

## Cleanup Procedure

Re-enable the service to return to the starting state, then restore the snapshot for a full rollback:

```bash
sudo systemctl enable --now rpcbind
systemctl is-active rpcbind
```

`enable --now` both enables at boot and starts immediately. Verification: `is-active` should report `active` again. If you also disabled other services, re-enable them the same way. Finally, shut down the VM and restore the `pre-service-audit` snapshot from the hypervisor menu so the VM matches its original state before you reuse it.

## Questions

1. What is the difference between a service being active and being enabled?
2. Why does `ss -tulpen` require `sudo` to show process names?
3. How can you tell whether a listener is exposed on all interfaces or only loopback?
4. Why must you keep SSH running while auditing services remotely?
5. When might masking a service be preferable to merely disabling it?

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [systemctl(1) — Linux manual page](https://man7.org/linux/man-pages/man1/systemctl.1.html) — Linux man-pages project. Accessed 2026-11-23.
- [ss(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [systemd.service(5) — Linux manual page](https://man7.org/linux/man-pages/man5/systemd.service.5.html) — Linux man-pages project. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
