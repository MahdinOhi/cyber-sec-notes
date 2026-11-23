---
title: Configure Nftables Lab
aliases:
  - nftables Configuration Lab
  - nft Ruleset Exercise
tags:
  - network-security
  - firewalls
  - nftables
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure Nftables Lab

> [!info]+ Key idea
>
> nftables is the modern packet-filtering framework in Linux and the replacement for iptables. In this lab you build a table with base chains, learn how hook priority decides order, add a default-deny input policy with narrow exceptions, inspect the ruleset, and keep a console-based rollback path so a mistake cannot isolate the host.

## Title

Configuring nftables on Ubuntu: tables, base chains, hook priorities, a default-deny ruleset, and safe rollback.

## Objective

By the end of this lab you will be able to:

1. Explain the nftables data model: tables, chains, rules, sets, and hooks.
2. Create an `inet` table with input, forward, and output base chains and choose hook priorities.
3. Write rules that match interfaces, connection states, source addresses, protocols, and ports.
4. Compare a before-and-after ruleset and predict the verdict for sample packets.
5. Delete a table or load a saved ruleset from the console to recover from lockout.

The theory behind this lab is in [[Firewall-Rules]], [[Packet-Filtering]], and [[Firewall-Rule-Ordering]].

## Difficulty

Intermediate. Some nftables syntax is new even to experienced iptables users, so read each rule carefully and verify after every change.

## Learning Outcomes

After this lab you can describe how base chains attach to netfilter hooks, explain why priority controls evaluation order, write a minimal but complete ruleset, use `nft list ruleset` and `nft -c` for verification, and restore a known-good configuration from a file or snapshot. You will also understand the relationship between nftables and the iptables compatibility layer.

## Prerequisites

- [[IP]], [[TCP]], [[UDP]], and [[ICMP]] fundamentals from `01-Networking-Fundamentals/`.
- [[Create-Linux-Firewall-Rules]] for netfilter hooks and connection tracking.
- Comfort with the Linux console and `sudo`.
- Console access to the VM and the ability to take snapshots.

## Required Tools

- Two Ubuntu 24.04 LTS VMs on a host-only network: `nft-host` (`192.168.56.20`) and `mgmt-vm` (`192.168.56.10`).
- nftables 1.0.x (`sudo apt install nftables`); confirm with `nft --version`.
- Optional: `test-vm` (`192.168.56.30`) to verify denied traffic.
- Hypervisor console and snapshot capability.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Take a snapshot (`fw-nft-clean`) before starting and keep a console session open. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never load experimental nftables rules on a public-facing host or a third-party system. Loading a DROP policy without an SSH exception can sever remote access. Save a working ruleset to a file before each change and know how to reload or flush it from the console.

The starting state is an empty or distribution-default ruleset. You will create a table named `inet labfw` with three base chains and populate them step by step.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"SSH 22 allowed"| N["nft-host 192.168.56.20"]
    T["test-vm 192.168.56.30"] -->|"SSH 22 denied"| N
    N --> L["loopback<br/>all traffic allowed"]
    Note["Base chains attach to hooks,<br/>priority orders chains at the same hook"]
```

The diagram highlights that the host both receives traffic from other VMs and generates its own outbound traffic; both paths need deliberate rules.

## IP Addressing Plan

| Role | Hostname | IP address | Firewall verdict | Rationale |
|---|---|---|---|---|
| Management | `mgmt-vm` | `192.168.56.10` | SSH accepted | Trusted administrator |
| nftables host | `nft-host` | `192.168.56.20` | rules applied here | Protected host |
| Untrusted test | `test-vm` | `192.168.56.30` | SSH dropped | Verifies default deny |
| Loopback | `lo` | `127.0.0.1` | accepted | Local processes |

All addresses are private lab addresses in `192.168.56.0/24`; no public IP is used.

## Safety Requirements

- Snapshot before the first `nft add` command and verify you can restore it from the console.
- Save the current ruleset with `sudo nft list ruleset > ~/nft-before.txt` before changes.
- Keep the SSH accept rule before any policy that drops traffic, and verify with `nft -c -f` before loading a file.
- Do not use `nft flush ruleset` on a machine you do not own; it removes every table on the system.
- Keep the lab isolated on a host-only network and use only private addresses and dummy credentials.
- Never test rules against public IPs or third-party systems.

## Initial Configuration

Confirm the version and save the baseline:

```bash
# Purpose: verify nftables is installed and record the starting ruleset.
nft --version
sudo nft list ruleset > ~/nft-before.txt
cat ~/nft-before.txt
```

Expected output shows `nftables v1.0.x (Lester Gooch #5)` or similar. `nft list ruleset` prints all tables; a fresh VM may show an empty output or a distribution table. If `nft: command not found`, install with `sudo apt install nftables`.

Open SSH from the management VM and keep the console open:

```bash
# Purpose: establish the management path before changing filters.
ssh labuser@192.168.56.20
```

## Step-by-Step Procedure

1. Create the table and base chains with permissive policies first (see Scripts). Use `nft -c -f` to check syntax before loading.
2. Verify with `sudo nft list ruleset` that table `labfw` exists with `input`, `forward`, and `output` chains.
3. Add the loopback accept rule and the established/related accept rule in the input chain.
4. Add the SSH accept rule restricted to `192.168.56.10` and an ICMP echo accept rule.
5. From `mgmt-vm`, confirm SSH still works. This is the mandatory safety checkpoint.
6. Change the input and forward chain policies from `accept` to `drop` with `nft add chain ...` replacement or by editing the ruleset file. Leave output as `accept`.
7. Re-test SSH from `mgmt-vm` (must work) and `test-vm` (must fail).
8. Add a rule that counts and drops invalid packets: `sudo nft add rule inet labfw input ct state invalid counter drop`.
9. Inspect the full ruleset and compare with `~/nft-before.txt`. Note the priority values that order the chains.
10. Rollback exercise: from the console, run `sudo nft flush ruleset` and reload `~/nft-before.txt` with `sudo nft -f ~/nft-before.txt`. Confirm connectivity returns.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `nft --version` | Show nftables version | No flags | User | `nftables v1.0.x ...` |
| `nft list ruleset` | Print all tables, chains, rules | No flags, or `list table inet labfw` | `sudo` to see all | Full ruleset listing |
| `nft -c -f FILE` | Check a ruleset file without loading | `-c` check only, `-f` file | `sudo` | No output on success; syntax error with line number otherwise |
| `nft -f FILE` | Load a ruleset from a file | `-f` file | `sudo` | No output on success |
| `nft add table inet NAME` | Create a table | `inet` handles IPv4 and IPv6 | `sudo` | No output; `File exists` if present |
| `nft add chain inet T C '{ type filter hook input priority 0; policy drop; }'` | Create a base chain | `type`, `hook`, `priority`, `policy` in braces | `sudo` | No output; quote braces in a shell |
| `nft add rule inet T C MATCH counter TARGET` | Append a rule | `counter` counts packets/bytes; targets `accept`, `drop` | `sudo` | No output; verify with `list` |
| `nft insert rule inet T C position N ...` | Insert a rule at position N | `position` selects index | `sudo` | No output; check numbering with `list -a` |
| `nft delete rule inet T C handle H` | Delete by handle | handle shown by `nft -a list table` | `sudo` | No output; wrong handle deletes another rule |
| `nft flush ruleset` | Remove all tables | No arguments | `sudo` | No output — destructive, use only in lab rollback |

Verification: after each command, run `sudo nft list table inet labfw` and confirm the chain or rule appears; after policy changes, test connectivity from both `mgmt-vm` and `test-vm`.

## Scripts

Save as `~/labfw.nft` on `nft-host`. It builds the complete ruleset in one file, which is safer than typing commands interactively.

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: default-deny host firewall.
table inet labfw {
    chain input {
        type filter hook input priority 0; policy drop;
        # Local loopback traffic is always trusted.
        iif "lo" accept
        # Replies to connections we initiated.
        ct state established,related accept
        # Drop malformed packets early.
        ct state invalid drop
        # SSH only from the management VM.
        ip saddr 192.168.56.10 tcp dport 22 ct state new accept
        # ICMP echo for diagnostics.
        ip protocol icmp icmp type echo-request accept
        # Count and drop anything else.
        counter drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Explanation: `table inet` covers both IPv4 and IPv6. `priority 0` is the conventional filter priority; lower numbers run earlier at the same hook. `iif "lo"` matches the input interface; `ct state` uses connection tracking; `ip saddr` restricts the SSH source; `ip protocol icmp icmp type echo-request` matches ping requests. `counter` keeps packet statistics. The final `counter drop` is redundant with the policy but makes drops visible. Test with `sudo nft -c -f ~/labfw.nft`, then load with `sudo nft -f ~/labfw.nft`. Expected result: no output on success; SSH from `192.168.56.10` still works. If you lose access, use the console to run `sudo nft flush ruleset` and reload the baseline.

## Expected Output

Illustrative `sudo nft list ruleset` output (nftables 1.0.x, Ubuntu 24.04):

```text
table inet labfw {
    chain input {
        type filter hook input priority filter; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 tcp dport 22 ct state new accept
        ip protocol icmp icmp type echo-request accept
        counter packets 18 bytes 1512 drop
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
    }
    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

The `priority filter` text is a named alias for priority 0 in newer nftables releases. Counter values are illustrative. The key observations are the `policy drop` on input and forward, and the SSH rule's source restriction.

## Packet-Level Explanation

nftables chains attach to hooks in the netfilter framework. The table below summarises the hooks used here.

| Hook | Direction / moment | Chain in this lab | Policy |
|---|---|---|---|
| prerouting | after arrival, before routing | none | n/a |
| input | packet destined for local host | `input` | drop |
| forward | packet routed through host | `forward` | drop |
| output | locally generated packet | `output` | accept |
| postrouting | before departure | none | n/a |

At the input hook, chains with lower priority run first. With one chain at priority 0, evaluation is top to bottom within the chain. A SYN from `192.168.56.10` to port 22 matches the source-restricted SSH rule and is accepted. The same SYN from `192.168.56.30` matches no allow rule and is dropped by the policy. An ICMP echo request matches the ICMP rule; an outbound web request matches the output policy ACCEPT; its reply matches `ct state established,related` on input. Connection tracking is what lets a stateful firewall distinguish a legitimate reply from an unsolicited inbound packet.

## Security Analysis

nftables improves on iptables with a unified syntax for IPv4 and IPv6, atomic rule replacement, sets and maps for compact matching, and better performance through fewer linear rule traversals. It is the default backend on modern Ubuntu releases, where the `iptables` command may be a compatibility wrapper around nftables.

The security value of this ruleset is a minimal attack surface: only SSH from one address, ICMP, and replies to outbound connections are permitted. Limitations include the need to maintain the ruleset as services change, the absence of application-layer inspection, and the operational risk of lockout. Atomic loading with `nft -f` reduces the window where a partial ruleset is active, but a wrong rule still takes effect immediately. Defence in depth means combining this host firewall with network-level controls and monitoring rather than relying on it alone.

## Verification

- `sudo nft list ruleset` shows table `inet labfw` with input/forward policies `drop` and output `accept`.
- SSH from `192.168.56.10` succeeds after loading the ruleset.
- SSH from `192.168.56.30` fails, and the counter on the final drop rule increases.
- `ping -c 2 192.168.56.20` from a lab VM succeeds (ICMP allowed).
- From `nft-host`, an outbound connection to a lab service succeeds (OUTPUT ACCEPT and conntrack).
- `sudo nft -c -f ~/labfw.nft` exits without errors before every load.
- After `nft flush ruleset` and reloading `~/nft-before.txt`, `nft list ruleset` matches the baseline.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Syntax error on `nft -f` | Unquoted braces in shell or wrong keyword | Use a file with `nft -c -f` first; check the reported line |
| SSH breaks after load | Missing or misplaced SSH rule | From console run `nft flush ruleset` and reload the known-good file |
| All traffic dropped including loopback | `iif "lo"` rule missing | Add it with `nft add rule inet labfw input iif "lo" accept` |
| Counter drop increments for expected traffic | Rule order or source address wrong | Compare with `nft -a list table inet labfw` and check source IP |
| `File exists` when adding table | Table already present | Delete with `nft delete table inet labfw` or edit the existing table |

## Cleanup

1. From the console, remove the lab table: `sudo nft delete table inet labfw` (or `sudo nft flush ruleset` if this VM had no other tables).
2. Confirm `sudo nft list ruleset` matches `~/nft-before.txt`.
3. Remove `~/labfw.nft` and `~/nft-before.txt` if not needed for a report.
4. Verify SSH from `mgmt-vm`, then shut down the VMs and restore the `fw-nft-clean` snapshot.

## Questions

1. What is the difference between a base chain and a regular chain?
2. How does hook priority affect evaluation order?
3. Why is the `established,related` rule placed before the final drop?
4. What does the `inet` family buy you compared with using `ip` alone?
5. Why is `nft -f` with a file safer than typing many `nft add` commands interactively?

## References

- [nftables wiki: Main page](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — netfilter project, current. Accessed 2026-11-23.
- [nftables wiki: Configuration and command usage](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes) — netfilter project, current. Accessed 2026-11-23.
- [`nft` man page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Debian nftables documentation](https://wiki.debian.org/nftables) — Debian project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
