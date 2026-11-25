---
title: Firewall Configuration Lab
aliases:
  - Firewall Configuration Lab
  - Linux Host Firewall Lab
tags:
  - operating-system-security
  - linux-security
  - firewall
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Firewall Configuration Lab

> [!info]+ Key idea
>
> A host firewall limits which network connections reach a machine. This lab builds a simple default-deny policy on an isolated Linux VM with `ufw`, keeps an SSH exception for management, and verifies allowed and denied traffic from a second VM.

## Title and Objective

This lab is called Firewall Configuration Lab. The objective is to understand host-level packet filtering and to apply a safe default-deny rule set in a disposable Ubuntu virtual machine. You will install and enable `ufw`, allow only management SSH and local loopback, test allowed and blocked traffic from a second VM on a private network, and keep a console rollback path.

This lab focuses on host hardening with `ufw`. The deeper nftables data model is covered in `03-Network-Security/Practical-Labs/Firewall-Configuration/Configure-Nftables-Lab.md`, which you should read for rule-order details. The theory here is in [[Netfilter-OS]] and [[UFW]].

## Difficulty

Intermediate. You need basic TCP and IP knowledge and comfort with `sudo`.

## Learning Outcomes

After you finish this lab you can:

1. Explain what a host firewall does and how it differs from a network firewall.
2. Enable `ufw` with a default-deny inbound policy and a default-allow outbound policy.
3. Add narrow allow rules for SSH from a management address.
4. Verify allowed and denied traffic from a second VM.
5. Disable the firewall and restore the baseline from the console.

## Prerequisites

- Two Ubuntu 24.04 LTS VMs on a host-only network `192.168.56.0/24`: `fw-host` at `192.168.56.20` and `mgmt-vm` at `192.168.56.10`.
- A snapshot of each VM named `firewall-clean`.
- Basic TCP and IP understanding from `01-Networking-Fundamentals/`.
- The concept notes [[Netfilter-OS]] and [[UFW]].

## Required Tools

- Two Ubuntu 24.04 LTS virtual machines on a host-only network.
- The `ufw` package: `sudo apt install ufw`.
- Client tools: `ssh`, `ping`, and `curl` or `nc` for tests.
- Hypervisor console access and snapshot support.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

The firewall runs on `fw-host`. `mgmt-vm` is the trusted management station allowed to use SSH. All addresses are private and local to the host-only network. Take a snapshot of both VMs before you begin, and keep a console session on `fw-host`.

The diagram shows which traffic is allowed.

```mermaid
flowchart TD
    M["mgmt-vm 192.168.56.10"] -->|"SSH 22 allowed"| H["fw-host 192.168.56.20"]
    H -->|"outbound allowed by default"| M
    H --> L["loopback all allowed"]
    H --> X["inbound other blocked"]
```

The asymmetric policy, allow outbound but deny inbound except SSH, is a common and safe host baseline.

## Initial Configuration

Install `ufw` on `fw-host` and confirm the starting state.

```bash
# Purpose: install ufw and show its current status.
sudo apt update
sudo apt install -y ufw
sudo ufw status verbose

# Purpose: save a baseline of the rules and confirm management connectivity.
sudo ufw show raw > ~/ufw-baseline.txt
ping -c 2 192.168.56.20
```

`ufw status verbose` prints the current policy and rules. `ufw show raw` prints the underlying rules in a detailed form. `ping -c 2` sends two echo requests to verify the host responds. These tests use only private addresses.

If `ufw` is not installed, install it. If the ping fails, check that both VMs are on the same host-only network before continuing.

## Safety Requirements

> [!warning]+ Avoid remote lockout
>
> Take a snapshot and keep a console session open before enabling the firewall. Add the SSH allow rule before you enable `ufw`. Never enable a default-deny policy on a machine you access only through SSH without an exception for your own address. Work only on `192.168.56.0/24` and never on the host or a public address.

- Apply the SSH rule for `192.168.56.10` before enabling the firewall.
- Keep `ufw` disabled until the rule is in place, or enable it only from the console.
- Test from `mgmt-vm` after every change.
- If you lose access, use the console to run `sudo ufw disable` or restore the snapshot.

## Step-by-Step Procedure

1. Install `ufw` and record the baseline on `fw-host`.
2. Set the default inbound policy to deny and the default outbound policy to allow.
3. Allow SSH from `192.168.56.10` on port 22.
4. Enable `ufw` and confirm status from the console.
5. From `mgmt-vm`, confirm SSH to `fw-host` still works.
6. Add an allow rule for loopback traffic and verify it with a local test.
7. From a third position or a local source, confirm that an unlisted port is blocked.
8. Inspect the numbered rule list and note the order.
9. Disable `ufw`, confirm the baseline, and restore snapshots.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo ufw default deny incoming` | Set the inbound default policy | `default` changes a policy | root | `Default incoming policy changed to 'deny'` |
| `sudo ufw default allow outgoing` | Set the outbound default policy | None additional | root | `Default outgoing policy changed to 'allow'` |
| `sudo ufw allow from 192.168.56.10 to any port 22 proto tcp` | Allow SSH from the management VM | `from`, `to`, `port`, `proto` narrow the rule | root | `Rule added` and `Rule added (v6)` |
| `sudo ufw enable` | Activate the firewall | None | root | `Firewall is active and enabled on system startup` |
| `sudo ufw status numbered` | List rules with indexes | `numbered` adds rule numbers | root | A numbered table of active rules |
| `sudo ufw delete 2` | Delete a rule by number | Takes a rule index | root | `Deleting ...` and confirmation prompt |
| `sudo ufw disable` | Deactivate the firewall | None | root | `Firewall stopped and disabled on system startup` |
| `ssh labuser@192.168.56.20` | Test allowed SSH from management | None | User on mgmt-vm | A shell prompt or a connection error |
| `ping -c 2 192.168.56.20` | Test ICMP from management | `-c` count | User | Two replies or 100 percent loss |

A script can apply the baseline rules in a safe order. Save it as `~/apply-ufw.sh` on `fw-host`.

```bash
#!/bin/bash
# Purpose: apply a conservative default-deny host firewall with an SSH exception.
# Authorized lab use only, inside fw-host. Run from the VM console.
set -euo pipefail
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.10 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Run it from the console with `bash ~/apply-ufw.sh`. The order matters: defaults and the SSH exception are set before the firewall is enabled.

## Expected Output

Illustrative `ufw status verbose` output:

```text
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.56.10
```

Illustrative numbered rules:

```text
[ 1] 22/tcp ALLOW IN 192.168.56.10
[ 2] 22/tcp (v6) ALLOW IN Anywhere (v6)
```

Illustrative management test after enabling:

```text
labuser@192.168.56.20's password:
Welcome to Ubuntu 24.04 LTS
```

Illustrative result of ping from a source without an allow rule:

```text
2 packets transmitted, 0 received, 100% packet loss
```

Output depends on the distribution and existing rules. Treat all values as illustrative.

## Technical Explanation

`ufw` is a front end for netfilter, the packet-filtering framework in the Linux kernel. It writes rules for iptables or nftables depending on the system configuration. A host firewall inspects packets as they arrive at or leave the machine, while a network firewall protects many hosts at a trust boundary. Both use the same idea: match a packet and apply a verdict.

The default policy is what happens when no rule matches. A default-deny inbound policy means an unsolicited packet is dropped unless an allow rule names it. A default-allow outbound policy lets the host reach network services and receive the replies through connection tracking. This combination is a practical host baseline because servers usually need to initiate outbound connections for updates and DNS.

Connection tracking is the mechanism that lets replies to outbound connections return even with a deny inbound default. The kernel records the outbound flow, so the reply matches an established connection rather than an unsolicited inbound packet. This is why web browsing still works after enabling a default-deny inbound policy.

Rule order matters because the first matching rule decides the verdict. `ufw status numbered` shows the order and lets you delete a specific rule by index. Testing with `sshd -T` is unrelated here; for the firewall you verify with `ufw status` and live traffic tests.

## Security Analysis

A host firewall reduces exposed services. With a default-deny inbound policy, only the ports you explicitly allow are reachable. This limits the attack surface even if a service is accidentally started with a listening socket. It also supports segmentation, because the allow rule can restrict a service to one management address.

The main operational risk is lockout. Enabling a deny policy without an SSH exception cuts your own access. The lab avoids this with a console session, an allow rule added first, and a snapshot. A second risk is stale rules that allow a service long after it was retired, so the rule list should be reviewed on a schedule.

Detection uses firewall logs. `ufw` can log denied packets when logging is enabled, and those entries show source addresses, ports, and interfaces. Repeated denies from one source may indicate scanning. Central collection preserves the evidence.

Mitigation is to keep the rule set small, use narrow source restrictions, and document each rule. Limitations include the fact that a host firewall cannot stop an attack that arrives through an allowed service, and that it operates at the network and transport layers. Application-layer controls and patching address those gaps.

## Verification

- `sudo ufw status verbose` shows `deny (incoming)` and `allow (outgoing)`.
- SSH from `mgmt-vm` at `192.168.56.10` works after enabling.
- A connection to a port with no allow rule from another address is refused or times out.
- `sudo ufw status numbered` lists the SSH rule with its source restriction.
- After `sudo ufw disable`, `sudo ufw status` reports inactive and connectivity returns to the baseline.
- The ping test to `192.168.56.20` matches the expected result before and after.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| SSH breaks after enabling | SSH rule missing or wrong source | Use the console to run `sudo ufw allow from 192.168.56.10 to any port 22 proto tcp` |
| `ufw` reports command not found | Package not installed | Install with `sudo apt install ufw` |
| All outbound traffic stops | Default outgoing policy set to deny | Fix with `sudo ufw default allow outgoing` from the console |
| A rule does not take effect | Rule order or wrong protocol | Inspect with `sudo ufw status numbered` and correct the protocol |
| IPv6 rules appear unexpectedly | `ufw` manages both families by default | Review `ufw status verbose` and confirm dual-stack behaviour is intended |
| Cannot delete a rule | Wrong index after a previous deletion | Re-list with `status numbered` and use the current index |

## Cleanup

1. From the console on `fw-host`, disable the firewall with `sudo ufw disable`.
2. Delete the numbered rules you added with `sudo ufw delete NUMBER` or reset with `sudo ufw reset` if this VM had no other rules.
3. Confirm `sudo ufw status` matches the baseline file.
4. Delete `~/apply-ufw.sh` and `~/ufw-baseline.txt`.
5. Shut down both VMs and restore the `firewall-clean` snapshots.

## Review Questions

1. How does a host firewall differ from a network firewall?
2. Why is a default-allow outbound policy common on hosts?
3. How does connection tracking let replies return under a deny inbound default?
4. Why must the SSH rule be added before enabling the firewall?
5. Name one limitation of a host firewall.

## References

- [UFW — Ubuntu Wiki](https://wiki.ubuntu.com/UncomplicatedFirewall), current. Accessed 2026-11-25.
- [ufw(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/ufw.8.html), current. Accessed 2026-11-25.
- [netfilter project documentation — netfilter Project](https://www.netfilter.org/documentation/), current. Accessed 2026-11-25.
- [Ubuntu Server Documentation: Firewalls — Canonical](https://documentation.ubuntu.com/server/how-to/networking/firewalls/), current. Accessed 2026-11-25.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls — NIST](https://doi.org/10.6028/NIST.SP.800-41r1), 2009. Accessed 2026-11-25.
