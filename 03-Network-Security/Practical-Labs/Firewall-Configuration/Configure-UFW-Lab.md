---
title: Configure UFW Lab
aliases:
  - Uncomplicated Firewall Lab
  - UFW Rule Configuration Exercise
tags:
  - network-security
  - firewalls
  - ufw
  - ubuntu
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure UFW Lab

> [!info]+ Key idea
>
> UFW (Uncomplicated Firewall) is a friendly command-line front end for netfilter on Ubuntu. In this lab you set sensible defaults, allow SSH only from your management VM, add and remove service rules, inspect the generated ruleset, and practise reverting everything from the console if you lock yourself out.

## Title

Configuring UFW on Ubuntu: default-deny, selective allows, numbered rules, and a reliable rollback path.

## Objective

By the end of this lab you will be able to:

1. Explain what UFW is and how it relates to iptables/nftables underneath.
2. Set default inbound and outbound policies and understand when they take effect.
3. Add allow and deny rules by port, source address, and interface, in a safe order.
4. Read `ufw status verbose`, `ufw status numbered`, and `ufw show raw` to verify rule order.
5. Delete rules safely and roll back to a known-good state using the console or a snapshot.

The theory behind this lab is in [[Firewall-Rules]], [[Host-Based-Firewalls]], and [[Firewall-Rule-Ordering]].

## Difficulty

Beginner. UFW is designed to be approachable; the main challenge is practising safe change management, not command complexity.

## Learning Outcomes

After this lab you can describe UFW's default policies, predict which rule will match a packet, use numbered rules to delete precisely, explain the difference between an allow rule and a default policy, and recover from a configuration that blocks SSH. You will also understand when UFW is appropriate and when a more expressive tool such as nftables is needed.

## Prerequisites

- Basic Linux networking from `01-Networking-Fundamentals/`: IP addresses, TCP/UDP ports, and SSH.
- [[Create-Linux-Firewall-Rules]] is helpful for the underlying netfilter concepts but is not required.
- Console access to the VM through the hypervisor.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Required Tools

- Two Ubuntu 24.04 LTS VMs on a host-only network: `ufw-host` (`192.168.56.20`) and `mgmt-vm` (`192.168.56.10`).
- UFW (`sudo apt install ufw`) and `iptables` or `nft` for inspecting the generated rules.
- Optional: a third `test-vm` (`192.168.56.30`) to confirm denied traffic.
- Hypervisor console access and the ability to take snapshots.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Take a snapshot (`fw-ufw-clean`) before enabling UFW. Keep a console session open. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never enable experimental UFW rules on a public-facing machine or a third-party system. The most common mistake is enabling UFW before allowing SSH from your management address; that can cut off your only remote path. Always add the SSH allow first.

UFW is disabled initially. `mgmt-vm` is the only source permitted to open SSH on `ufw-host`; a local lab web service on port 8000 will be allowed to demonstrate a second service.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"SSH 22 allowed"| U["ufw-host 192.168.56.20"]
    T["test-vm 192.168.56.30"] -->|"SSH 22 denied"| U
    U --> W["Local lab web service<br/>tcp/8000"]
    Note["UFW evaluates user rules first,<br/>then the default policy"]
```

The diagram shows that the same destination port can be allowed or denied depending on the source address. That source sensitivity is the core skill in this lab.

## IP Addressing Plan

| Role | Hostname | IP address | Rule applied | Expected result |
|---|---|---|---|---|
| Management | `mgmt-vm` | `192.168.56.10` | allow SSH from this IP | SSH succeeds |
| Firewall host | `ufw-host` | `192.168.56.20` | UFW enabled | local services protected |
| Untrusted test | `test-vm` | `192.168.56.30` | no allow rule | SSH fails |
| Local web | `ufw-host` | `127.0.0.1:8000` | allow tcp/8000 | lab page reachable |

All addresses remain inside `192.168.56.0/24`; no public address is contacted.

## Safety Requirements

- Snapshot before starting and know how to restore it from the hypervisor console.
- Add the SSH allow rule before `ufw enable`; verify with `ufw status` before enabling.
- Never run `ufw reset` on a machine you do not own — it deletes all user rules and disables the firewall.
- Keep the lab on a host-only network; do not bridge it to a production network.
- Use only private addresses and the dummy credentials `labuser` / `Lab-Only-Password-123`.
- Do not test rules against public IPs or third-party systems.

## Initial Configuration

Check UFW's state and record the baseline:

```bash
# Purpose: confirm UFW is installed and currently inactive.
sudo ufw status verbose
sudo iptables -S > ~/ufw-before.txt
```

Expected output for the status command:

```text
Status: inactive
```

`iptables -S` records the underlying rules before UFW adds any. If `ufw: command not found`, install with `sudo apt install ufw`.

Set the defaults before enabling:

```bash
# Purpose: define default policies (deny inbound, allow outbound).
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw status verbose
```

`default deny incoming` means anything not explicitly allowed is dropped; `default allow outgoing` lets the host initiate connections. Expected output now shows `Default: deny (incoming), allow (outgoing), disabled (routed)`. These changes are staged but do not take effect until UFW is enabled.

## Step-by-Step Procedure

1. On `mgmt-vm`, open an SSH session to `ufw-host` and keep it running. Also open the VM console.
2. On `ufw-host`, allow SSH from the management IP: `sudo ufw allow from 192.168.56.10 to any port 22 proto tcp`.
3. Allow the local lab web service: `sudo ufw allow 8000/tcp`.
4. Verify rules before enabling: `sudo ufw status numbered`. Confirm the SSH rule is present.
5. Enable UFW: `sudo ufw enable`. Confirm with `sudo ufw status verbose`.
6. From `mgmt-vm`, re-test SSH. If it fails, do not panic — use the console or restore the snapshot.
7. From `test-vm`, attempt SSH to `ufw-host`: `ssh -o ConnectTimeout=5 labuser@192.168.56.20`. It should fail.
8. Add an explicit deny rule for demonstration: `sudo ufw deny from 192.168.56.30 to any port 22 proto tcp`. Inspect with `ufw status numbered`.
9. Delete a rule by number: `sudo ufw status numbered` then `sudo ufw delete 2`. Re-check status and confirm the intended rule was removed.
10. Inspect the generated rules with `sudo ufw show raw` or `sudo iptables -S`, and compare with `~/ufw-before.txt`.
11. Rollback exercise: disable UFW with `sudo ufw disable`, confirm rules are gone, then re-enable from the clean snapshot to finish.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `ufw status verbose` | Show state, defaults, and rules | `verbose` adds logging and default detail | `sudo` | `Status: active`, `Default: deny (incoming)...` |
| `ufw status numbered` | Number rules for deletion | `numbered` prefixes `[ 1]` | `sudo` | Numbered allow/deny lines |
| `ufw default DENY\|ALLOW DIRECTION` | Set default policy | direction is `incoming`, `outgoing`, or `routed` | `sudo` | `Default incoming policy changed to 'deny'` |
| `ufw allow PORT/PROTO` | Allow a port | `8000/tcp`, `53/udp`, or `proto tcp` with `port` | `sudo` | `Rule added` / `Rule added (v6)` |
| `ufw allow from IP to any port PORT proto PROTO` | Allow a specific source | `from`, `to any port`, `proto` refine the match | `sudo` | `Rule added` |
| `ufw deny from IP to any port PORT proto PROTO` | Deny a specific source | same syntax as allow | `sudo` | `Rule added` |
| `ufw delete NUMBER` | Delete a numbered rule | `delete` followed by the index from `status numbered` | `sudo` | `Rule deleted`; deleting the wrong number removes the wrong rule |
| `ufw enable` / `ufw disable` | Turn enforcement on or off | No flags; enable applies staged rules | `sudo` | `Firewall is active and enabled on system startup` / `Firewall stopped and disabled on system startup` |
| `ufw show raw` | Show generated iptables/nftables rules | `raw` prints underlying rules | `sudo` | Many `-j` lines from the backend |
| `ufw logging on` | Enable logging | `on`, `off`, or `low`/`medium`/`high`/`full` | `sudo` | `Logging enabled` |

Verification after each command: re-run `sudo ufw status numbered` and confirm the exact rule list; test connectivity from `mgmt-vm` and `test-vm` to confirm the behavioural effect.

## Scripts

Save as `~/configure-ufw.sh` on `ufw-host`. It stages rules, verifies the SSH allow exists, then enables the firewall.

```bash
#!/usr/bin/env bash
# Purpose: stage and enable a minimal UFW policy with a safe SSH exception.
set -euo pipefail
MGMT_IP="192.168.56.10"

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from "$MGMT_IP" to any port 22 proto tcp
sudo ufw allow 8000/tcp

echo "Staged rules:"
sudo ufw status numbered

if ! sudo ufw status | grep -q "$MGMT_IP 22/tcp"; then
  echo "ABORT: SSH allow rule not found; UFW left disabled." >&2
  exit 1
fi

sudo ufw enable
sudo ufw status verbose
```

`set -euo pipefail` stops on errors, and the grep guard ensures UFW is not enabled without the management SSH rule. Expected output is the staged rule list followed by `Firewall is active and enabled on system startup` and the verbose status. If the grep pattern does not match your UFW output format, the script aborts safely; inspect `ufw status` and adjust the pattern before retrying.

## Expected Output

Illustrative `sudo ufw status numbered` output (UFW 0.36.x, Ubuntu 24.04):

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    192.168.56.10
[ 2] 8000/tcp                   ALLOW IN    Anywhere
[ 3] 22/tcp                     DENY IN     192.168.56.30
[ 4] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

Rule 1 is the critical SSH exception. The IPv6 rule shown at [4] exists by default; in this IPv4-only lab it is harmless, but it is a reminder to review both address families in production. Traffic from `192.168.56.30` to port 22 matches rule 3 and is denied, while traffic from `192.168.56.10` matches rule 1 first and is allowed — demonstrating that order matters even though UFW hides much of the underlying complexity.

## Packet-Level Explanation

UFW translates its simple commands into netfilter rules. The table shows how each UFW concept maps to a packet field.

| UFW concept | Underlying match | Packet field examined | Effect in this lab |
|---|---|---|---|
| `from 192.168.56.10` | source address | IP source | only mgmt VM matches rule 1 |
| `to any port 22` | destination port | TCP destination port | SSH traffic only |
| `proto tcp` | protocol number 6 | IP protocol | UDP to port 22 not matched |
| `allow` target | `ACCEPT` | rule verdict | packet delivered locally |
| `deny` target | `DROP` | rule verdict | packet silently discarded |
| default deny incoming | chain policy | no explicit rule | unmatched inbound packets dropped |
| conntrack state | established/related | connection tracking | replies to outbound traffic allowed |

An inbound SYN from `192.168.56.10` to port 22 matches rule 1 and is accepted. The same SYN from `192.168.56.30` fails rule 1, matches rule 3, and is denied. A SYN to port 8000 matches rule 2 and is accepted. Anything else — for example a SYN to port 23 — matches no rule and is dropped by the default policy. Because UFW also installs conntrack rules, replies to connections initiated by `ufw-host` are allowed without explicit rules.

## Security Analysis

UFW is appropriate for single-host protection where clarity and speed matter more than advanced matching. It supports source, destination, port, protocol, interface, and basic rate limiting, which covers most host-firewall needs. Its limitations include limited support for complex multi-bridge or policy-routing scenarios, no native application-aware filtering, and an abstraction that can hide rule interactions — which is why `ufw show raw` and `ufw status numbered` matter.

The main risk in this lab is operational rather than technical: enabling UFW without an SSH exception isolates the host. The mitigation is procedural — stage rules, verify, keep console access, and snapshot. From a security standpoint, default-deny with a minimal allow list reduces exposed services to exactly what you intend. It does not protect against malicious traffic that arrives through an allowed port, so host hardening and patching remain necessary complements.

## Verification

- `sudo ufw status verbose` shows `Status: active`, `Default: deny (incoming)`, and the three rules.
- SSH from `192.168.56.10` succeeds after enabling.
- SSH from `192.168.56.30` fails (timeout), and the explicit deny rule appears in `status numbered`.
- A connection to port 8000 from any lab VM succeeds.
- A connection to an unlisted port, for example `nc -vz 192.168.56.20 23`, fails.
- `sudo ufw delete N` removes exactly the rule shown at position N in a fresh `status numbered`.
- After `sudo ufw disable`, `status` reads `Status: inactive` and the generated rules disappear from `iptables -S`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| SSH fails immediately after enable | SSH allow rule missing or wrong source | Use console to run `sudo ufw allow from 192.168.56.10 to any port 22 proto tcp`, or restore snapshot |
| `ufw delete 2` removes the wrong rule | Rule numbers shifted after an earlier delete | Run `ufw status numbered` immediately before each delete |
| UFW active but a port is still open | Rule added after an allow-any, or service bound to loopback only | Inspect `ufw show raw` and check `ss -lntp` |
| IPv6 rule appears unexpectedly | UFW manages IPv6 by default | Harmless in this lab; disable in `/etc/default/ufw` if you do not use IPv6 |
| `ufw enable` warns about SSH | Rule ordering concern | Confirm rule exists, then proceed only with console access available |

## Cleanup

1. From the console, run `sudo ufw disable` and confirm `Status: inactive`.
2. Optionally reset to a clean state with `sudo ufw reset` (lab VM only), then answer `y` to the prompt. This deletes all user rules.
3. Remove `~/configure-ufw.sh` and `~/ufw-before.txt`.
4. Verify SSH from `mgmt-vm` still works, then shut down the VMs and restore the `fw-ufw-clean` snapshot.

## Questions

1. Why must the SSH allow be added before `ufw enable`?
2. What is the difference between a default policy and an explicit deny rule?
3. Why can rule numbers change between two `ufw status numbered` calls?
4. What does `ufw show raw` help you diagnose?
5. When would you choose nftables over UFW on a Linux host?

## References

- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [ufw man page](https://manpages.ubuntu.com/manpages/noble/man8/ufw.8.html) — Ubuntu manpages, Ubuntu 24.04. Accessed 2026-11-23.
- [netfilter project documentation](https://www.netfilter.org/documentation/) — netfilter project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Linux `ss` man page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
