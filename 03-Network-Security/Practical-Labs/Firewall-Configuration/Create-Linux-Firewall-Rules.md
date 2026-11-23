---
title: Create Linux Firewall Rules Lab
aliases:
  - Linux Firewall Rules Lab
  - iptables Rules Exercise
tags:
  - network-security
  - firewalls
  - linux
  - iptables
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create Linux Firewall Rules Lab

> [!info]+ Key idea
>
> A firewall rule tells the kernel what to do with a packet that matches a set of conditions. In this lab you build a small ruleset with `iptables`, learn how chains and rule order decide the outcome, allow only selected traffic, and practise a safe rollback so a mistake never cuts off your own SSH session.

## Title

Creating Linux firewall rules with iptables: netfilter hooks, rule order, a default-deny host policy, and a snapshot-based rollback.

## Objective

By the end of this lab you will be able to:

1. Describe the five netfilter hooks and the built-in chains used by `iptables`.
2. Read a ruleset with `iptables -L -n -v --line-numbers` and explain what each column means.
3. Add, insert, and delete rules in the correct order, including an SSH allow rule before a default drop.
4. Build a before-and-after ruleset that permits loopback, established connections, SSH from a management IP, and ICMP, while dropping everything else.
5. Roll back safely using the console or a VM snapshot if remote access is lost.

The theory behind this lab is in [[Firewall-Rules]], [[Packet-Filtering]], [[Firewall-Rule-Ordering]], and [[Firewall-Fundamentals]].

## Difficulty

Beginner to intermediate. You need basic Linux networking and an understanding of TCP/UDP ports and IP addresses.

## Learning Outcomes

After this lab you can explain how a packet traverses netfilter, predict which rule will match a given packet, write rules with explicit source and destination conditions, verify them with counters and test connections, and recover from a self-inflicted lockout. You will also understand why iptables is considered legacy and how it relates to the nftables lab.

## Prerequisites

- [[TCP]], [[UDP]], [[IP]], and [[ICMP]] fundamentals from `01-Networking-Fundamentals/`.
- [[Firewall-Rule-Ordering]] and [[Default-Deny-Policies]] from Module 3 if already available.
- Linux command line: `sudo`, reading configuration files, and basic network commands (`ip`, `ping`, `ssh`).
- An Ubuntu 24.04 LTS VM with console access through the hypervisor (not only SSH).

## Required Tools

- Two Ubuntu 24.04 LTS VMs on a host-only network: `fw-host` (`192.168.56.20`, the firewall) and `mgmt-vm` (`192.168.56.10`, the management station).
- `iptables` (`sudo apt install iptables`) and `iptables-persistent` only if you want rules to survive a reboot — do not enable persistence in this lab.
- Hypervisor console access to the VMs (VirtualBox viewer, VMware console, or cloud serial console equivalent).
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation is mandatory and lockout is a real risk
>
> Take a snapshot (`fw-iptables-clean`) before changing any rule. Work from the VM console, not only over SSH. Use only `192.168.56.0/24`, and use the dummy credentials `labuser` / `Lab-Only-Password-123`. Never apply experimental rules to a public-facing host or a third-party system. A rule that drops SSH can sever your only remote path; the rollback procedure in this lab is part of the exercise, not an optional extra.

`fw-host` is the machine you protect. `mgmt-vm` is the only host allowed to open SSH. A third optional VM can test that other sources are blocked.

## Network Topology

```mermaid
flowchart LR
    M["Management VM<br/>192.168.56.10"] -->|"SSH 22, ICMP"| F["fw-host<br/>192.168.56.20<br/>iptables"]
    T["Test VM<br/>192.168.56.30"] -->|"SSH 22 (should be blocked)"| F
    F --> L["Local processes<br/>loopback 127.0.0.1"]
```

The firewall inspects traffic entering and leaving `fw-host`. Rules are evaluated top to bottom in each chain, and the first matching rule decides the fate of the packet.

## IP Addressing Plan

| Role | Hostname | IP address | Allowed through firewall | Notes |
|---|---|---|---|---|
| Management | `mgmt-vm` | `192.168.56.10` | SSH (22), ICMP | Trusted source |
| Firewall host | `fw-host` | `192.168.56.20` | local services | Rules applied here |
| Untrusted test | `test-vm` | `192.168.56.30` | nothing inbound | Verifies default drop |
| Loopback | — | `127.0.0.1` | all local traffic | Always allow |

All addresses are in the private `192.168.56.0/24` lab range; no public IP is involved.

## Safety Requirements

- Snapshot before the first rule and confirm you can restore it from the hypervisor console.
- Keep a console session open to `fw-host` throughout the lab; do not rely solely on SSH.
- Never use `iptables -F` without first setting a permissive policy or having console access — flushing can expose services or, with a drop policy, isolate the machine.
- Do not save rules with `iptables-save` to a boot-persistent location during this lab.
- Use only lab VMs, private addresses, and dummy credentials. Never target a public IP or a third-party system.
- Add the SSH allow rule before changing the default INPUT policy to DROP.

## Initial Configuration

Inspect the starting state and save it for comparison:

```bash
# Purpose: record the baseline ruleset before any change.
sudo iptables -L -n -v --line-numbers > ~/iptables-before.txt
sudo iptables -S > ~/iptables-before-S.txt
cat ~/iptables-before.txt
```

`iptables -L` lists rules, `-n` disables DNS name resolution (faster and clearer), `-v` adds packet/byte counters, and `--line-numbers` numbers rules for editing. `iptables -S` prints rules in a format suitable for re-creation. On a fresh Ubuntu VM each built-in chain usually shows `policy ACCEPT` with no rules. Expected output resembles:

```text
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination
```

If you get `iptables: command not found`, install with `sudo apt install iptables`. If you see permission errors, use `sudo`.

Record the interface name and current addresses:

```bash
# Purpose: confirm interface names used in rules.
ip -br addr show
```

## Step-by-Step Procedure

1. From `mgmt-vm`, confirm SSH works: `ssh labuser@192.168.56.20` and accept the host key. Keep this session open in one terminal; use the VM console in another.
2. On `fw-host`, add the loopback allow rule: `sudo iptables -A INPUT -i lo -j ACCEPT`.
3. Add the established/related rule so replies to outbound connections are allowed: `sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`.
4. Add the SSH allow rule restricted to the management IP: `sudo iptables -A INPUT -p tcp -s 192.168.56.10 --dport 22 -m conntrack --ctstate NEW -j ACCEPT`.
5. Add an ICMP allow rule for diagnostics: `sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT`.
6. Verify from `mgmt-vm` that SSH still works before proceeding. This is the critical safety checkpoint.
7. Change the INPUT policy to DROP: `sudo iptables -P INPUT DROP`. Also set FORWARD to DROP: `sudo iptables -P FORWARD DROP`. Leave OUTPUT as ACCEPT.
8. Re-test: SSH from `mgmt-vm` must work; SSH from `test-vm` must fail; `ping` must work; outbound `curl` or `apt` from `fw-host` must still work.
9. Inspect rule order with `iptables -L -n -v --line-numbers` and compare with the before file.
10. Deliberately test rule order: insert a broad DROP above the SSH allow with `-I INPUT 2 -p tcp --dport 22 -j DROP`, observe SSH from `mgmt-vm` failing, then delete that line with `iptables -D INPUT 2`. Restore from snapshot if access is lost.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `iptables -L -n -v --line-numbers` | List rules with counters and numbers | `-L` list, `-n` numeric, `-v` verbose, `--line-numbers` index | `sudo` | Table with `num`, `pkts`, `target`, `source`, `destination` |
| `iptables -S` | Print rules as commands | No chain name prints all | `sudo` | `-A INPUT -i lo -j ACCEPT` etc. |
| `iptables -A CHAIN rule -j TARGET` | Append a rule | `-A` append at end; `-j` jump to target | `sudo` | No output on success |
| `iptables -I CHAIN N rule` | Insert at position N | `-I` insert; `1` puts it first | `sudo` | No output; verify with `-L` |
| `iptables -D CHAIN N` | Delete rule number N | `-D` delete by number or rule spec | `sudo` | No output; `Index of insertion too big` if N is invalid |
| `iptables -P CHAIN TARGET` | Set the chain policy | `-P` policy, target `ACCEPT` or `DROP` | `sudo` | No output; verify with `-L` |
| `iptables -F` | Flush all rules | `-F` delete every rule in every chain | `sudo` | No output — dangerous with a DROP policy |
| `iptables -Z` | Zero counters | `-Z` resets packet/byte counters | `sudo` | No output |

Verification after each command: re-list with `iptables -L -n -v --line-numbers` and check that the rule appears in the intended position and that its packet counter increases when you generate matching traffic.

## Scripts

Save as `~/build-fw.sh` on `fw-host`. It implements the before-to-after change in a safe order and stops if the SSH rule is missing.

```bash
#!/usr/bin/env bash
# Purpose: build a minimal default-deny host firewall with a safe allow list.
set -euo pipefail
MGMT_IP="192.168.56.10"

# 1. Allow local loopback traffic.
sudo iptables -A INPUT -i lo -j ACCEPT
# 2. Allow replies to connections this host initiates.
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# 3. Allow new SSH only from the management VM.
sudo iptables -A INPUT -p tcp -s "$MGMT_IP" --dport 22 \
  -m conntrack --ctstate NEW -j ACCEPT
# 4. Allow ICMP echo requests for diagnostics.
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Safety check: confirm the SSH allow exists before dropping by default.
if ! sudo iptables -S | grep -q -- "-s $MGMT_IP/32 -p tcp -m tcp --dport 22"; then
  echo "ABORT: SSH allow rule missing; policies unchanged." >&2
  exit 1
fi

sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
echo "Default-deny ruleset applied. Verify SSH before closing the console."
```

`set -euo pipefail` makes the script exit on any error, and the explicit `grep` check prevents a policy change without the SSH allow. Rules apply immediately; there is no service to restart. Expected output is the final echo line. If the grep pattern does not match your iptables output format, the script aborts safely — inspect `iptables -S` and adjust the pattern.

## Expected Output

Illustrative `iptables -L -n -v --line-numbers` output after the script (iptables 1.8.x, Ubuntu 24.04):

```text
Chain INPUT (policy DROP 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1       12   960 ACCEPT     all  --  lo     *       0.0.0.0/0            0.0.0.0/0
2       31  3120 ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0  ctstate RELATED,ESTABLISHED
3        6   360 ACCEPT     tcp  --  *      *       192.168.56.10        0.0.0.0/0  tcp dpt:22 ctstate NEW
4        4   336 ACCEPT     icmp --  *      *       0.0.0.0/0            0.0.0.0/0  icmptype 8

Chain FORWARD (policy DROP 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination

Chain OUTPUT (policy ACCEPT 45 packets, 4600 bytes)
```

Rule 3's source is restricted to the management VM. Counters are illustrative; yours will differ. SSH from `192.168.56.30` should now time out while SSH from `192.168.56.10` succeeds.

## Packet-Level Explanation

A packet entering the host traverses netfilter hooks in a fixed order. The table shows where each built-in chain sits.

| Hook / chain | When it runs | Common use in this lab |
|---|---|---|
| PREROUTING | Before routing decision | NAT (not used here) |
| INPUT | Destined for the local host | All four INPUT rules |
| FORWARD | Routed through the host | Policy set to DROP |
| OUTPUT | Generated by local processes | Left at ACCEPT |
| POSTROUTING | After routing decision | NAT (not used here) |

For an inbound SSH SYN from `192.168.56.10`, the fields examined are: source IP `192.168.56.10`, destination IP `192.168.56.20`, protocol `6` (TCP), destination port `22`, and connection state `NEW`. Rule 1 does not match because the interface is not `lo`; rule 2 does not match because the state is NEW; rule 3 matches all conditions and accepts. A SYN from `192.168.56.30` fails rule 3's source check, matches no other rule, and falls through to the INPUT policy DROP. A reply packet from an established SSH session matches rule 2 via `conntrack`, which tracks connection state so you do not need to write reverse rules.

The practical lesson is that rule order is semantics: inserting a broad DROP above the SSH allow changes the outcome for the same packet. Because the first match wins, narrow allows must come before broad drops.

## Security Analysis

iptables is the legacy command-line interface to the kernel's netfilter framework; on modern systems nftables is the replacement (see [[Configure-Nftables-Lab]]), and distributions may implement iptables commands through an nftables compatibility layer. The concepts — hooks, chains, first-match evaluation, and connection tracking — are the same in both.

The root cause this lab addresses is that a host with no firewall accepts all inbound connections. A default-deny INPUT policy with a minimal allow list reduces the attack surface to the services you intentionally expose. Strengths of the approach include fine-grained control over source, destination, protocol, port, interface, and state. Limitations include the risk of self-lockout, the need to maintain rules as services change, and the fact that a host firewall does not protect against attacks that arrive through an allowed service. A split architecture — host firewall plus an upstream network firewall — is more resilient than either alone.

## Verification

- `iptables -L -n -v --line-numbers` shows INPUT policy DROP with rules 1-4 in the order above.
- SSH from `mgmt-vm` (`192.168.56.10`) succeeds after the policy change.
- SSH from `test-vm` (`192.168.56.30`) fails with a timeout or `Connection refused`/`No route`.
- `ping 192.168.56.20` from either VM succeeds because ICMP echo is allowed.
- From `fw-host`, `ping -c 2 8.8.8.8` is not required; instead verify outbound with `curl http://192.168.56.80` inside the lab — OUTPUT ACCEPT allows it.
- Rule counters increase for matched traffic; use `iptables -Z` then repeat a test to see a single counter move.
- After the deliberate bad DROP insertion, `iptables -D INPUT 2` restores access.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| SSH breaks after applying rules | SSH allow rule missing or below a DROP | Check `iptables -S`; delete the offending rule or restore the snapshot from console |
| `iptables -D INPUT N` deletes the wrong rule | Rule numbers shifted | Re-list with `--line-numbers` immediately before deleting |
| Ping works but SSH does not from trusted IP | Wrong source IP in rule 3 | Confirm `mgmt-vm` address with `ip addr` and update the rule |
| Outbound connections fail | OUTPUT policy accidentally set to DROP | From console run `sudo iptables -P OUTPUT ACCEPT` |
| `iptables-save` shows nothing | Rules are runtime only | Expected in this lab; persistence was deliberately not enabled |
| Commands work on one VM but not another | iptables installed through nftables compatibility backend | Compare `iptables -V`; behaviour is equivalent for these rules |

## Cleanup

1. From the console, restore permissive defaults: `sudo iptables -P INPUT ACCEPT`, `sudo iptables -P FORWARD ACCEPT`, `sudo iptables -P OUTPUT ACCEPT`.
2. Flush the rules: `sudo iptables -F` and `sudo iptables -X` if you created custom chains. Confirm with `iptables -L` that all chains are empty and ACCEPT.
3. Remove `~/build-fw.sh`, `~/iptables-before.txt`, and `~/iptables-before-S.txt`.
4. Verify SSH still works after cleanup, then shut down the VMs and restore the `fw-iptables-clean` snapshot.

## Questions

1. Which netfilter chain sees a packet destined for the firewall host itself?
2. Why must the SSH allow rule come before the default DROP policy takes effect?
3. What does `-m conntrack --ctstate ESTABLISHED,RELATED` achieve?
4. Why is it unsafe to run `iptables -F` while the INPUT policy is DROP?
5. How does iptables relate to nftables on a modern Ubuntu system?

## References

- [iptables man page](https://www.netfilter.org/documentation/HTML/ch06s-07.html) — netfilter project, current. Accessed 2026-11-23.
- [netfilter hooks and packet flow documentation](https://www.netfilter.org/documentation/HTML/ch03s02.html) — netfilter project, current. Accessed 2026-11-23.
- [nftables wiki: Migration from iptables](https://wiki.nftables.org/wiki-nftables/index.php/Moving_from_iptables_to_nftables) — netfilter project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
