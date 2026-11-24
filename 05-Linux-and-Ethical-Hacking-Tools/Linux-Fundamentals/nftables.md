---
title: nftables
aliases:
  - nft command
  - nftables firewall
tags:
  - linux
  - security
  - firewall
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# nftables

> [!info]+ Key idea
> nftables is the modern packet filtering framework for Linux, configured with the `nft` command. It replaces the separate iptables tools with one syntax, one ruleset, and atomic updates, while attaching chains to the same [[Netfilter]] hooks. Verification always starts with `nft list ruleset`, which reads the live kernel state.

## Fundamentals: what changed from iptables

nftables was merged into the Linux kernel in 3.13 and became the default firewall backend in Debian 10, Ubuntu 20.04, Fedora 32, and RHEL 8. It solves several problems in the older [[iptables]] family:

- iptables has separate commands for IPv4, IPv6, ARP, and bridging. nftables uses address families, especially `inet` for IPv4 and IPv6 together.
- iptables uses many predefined tables and chains. nftables lets the administrator create tables and chains with chosen hook types and priorities.
- iptables updates rules one at a time, which creates brief inconsistent states. nftables loads a whole ruleset atomically through a netlink transaction.
- iptables chain traversal is linear. nftables can use sets and maps, which are implemented efficiently in the kernel.

The basic object hierarchy is:

- A table belongs to an address family such as `inet`, `ip`, `ip6`, `arp`, or `bridge`.
- A chain belongs to a table and is either a base chain attached to a Netfilter hook or a regular chain reached by a jump.
- A rule belongs to a chain and consists of expressions followed by a verdict.
- Sets and maps are named collections used for efficient matching.

> [!important]+ Check the live ruleset, not the file
> A ruleset file can be edited without being loaded. `nft list ruleset` prints what the kernel is actually enforcing. This distinction is a frequent source of firewall incidents.

## Technical internals: syntax and evaluation

### A complete minimal ruleset

The following file implements a simple host firewall. It is illustrative and should be tested in a lab VM.

```nft
table inet labfilter {
    set trusted_hosts {
        type ipv4_addr
        elements = { 192.168.56.1, 192.168.56.2 }
    }

    chain input {
        type filter hook input priority filter
        policy drop

        ct state established,related accept
        ct state invalid drop
        iif "lo" accept
        ip saddr @trusted_hosts tcp dport 22 accept
        tcp dport 443 accept
        limit rate 5/minute log prefix "nft-drop " drop
    }

    chain forward {
        type filter hook forward priority filter
        policy drop
    }

    chain output {
        type filter hook output priority filter
        policy accept
    }
}
```

Key elements:

- `table inet labfilter` creates a table handling IPv4 and IPv6.
- `set trusted_hosts` declares a named set of IPv4 addresses. The `@` prefix references it.
- `type filter hook input priority filter` creates a base chain attached to the `INPUT` hook. The symbolic priority `filter` equals 0.
- `policy drop` sets the default verdict for unmatched packets.
- `ct state established,related accept` allows reply traffic.
- `ct state invalid drop` discards malformed or untracked packets early.
- `iif "lo" accept` allows loopback traffic. Interface names are quoted.
- `limit rate 5/minute log prefix "nft-drop " drop` limits log volume before dropping.

The language identifier for these blocks is `nft`, which Obsidian renders as plain code with reasonable readability. Where a tool requires a different identifier, `text` is also acceptable.

### Expression order and verdicts

Expressions in a rule are evaluated left to right. Matching narrows the packet set. The final token is usually a verdict such as `accept`, `drop`, `reject`, `jump`, or `return`. If no verdict is present, the rule counts or logs and evaluation continues.

Common expressions include:

- `ct state` matches connection tracking state.
- `iif` and `oif` match input and output interfaces.
- `ip saddr` and `ip daddr` match IPv4 addresses.
- `ip6 saddr` and `ip6 daddr` match IPv6 addresses.
- `tcp dport` and `udp dport` match destination ports.
- `tcp flags syn` matches TCP flags.
- `icmp type` and `icmpv6 type` match control message types.
- `meta nfproto` matches the protocol family.
- `counter` attaches a packet and byte counter.
- `log prefix "text"` writes to the kernel log.

### Named sets and maps

A set stores values for efficient lookup. Sets can be static or dynamic. A dynamic set can be populated by a rule, for example to implement a simple block list:

```nft
table inet labblock {
    set offenders {
        type ipv4_addr
        flags dynamic, timeout
        timeout 1h
    }

    chain input {
        type filter hook input priority filter
        policy accept
        ip saddr @offenders drop
        tcp dport 22 ct state new add @offenders { ip saddr } drop
    }
}
```

This adds a source address to the set for one hour when it attempts a new SSH connection, then drops the packet. Such a rule can deny service to legitimate users if triggered accidentally, so test carefully.

A map associates keys with values, for example mapping destination ports to verdicts or counters.

### Atomic loading

`nft -f file` loads a ruleset in a single transaction. If any rule has a syntax error, the transaction is aborted and the previous ruleset remains active. This is safer than applying rules one by one.

## Security analysis: failure modes and bypass

Common nftables problems include the following.

Wrong hook or family. A rule in an `ip` table does not see IPv6 traffic. A rule in `INPUT` does not see forwarded traffic. Detection uses `nft list chains` and tracing. Remediation moves the chain or uses `inet`.

Policy accept with no drop rule. A table may exist while the effective policy allows everything. Detection uses `nft list ruleset` and checking each base chain's policy. Remediation sets explicit drop policies.

Rule ordering mistakes. A broad accept before a drop makes the drop unreachable. Detection uses `nft list ruleset` with counters enabled. Remediation reorders rules.

Conflicts with other frameworks. On some systems iptables rules coexist with nftables rules through compatibility layers. A packet may hit an iptables rule before the nftables chain depending on hook priority. Detection uses both `nft list ruleset` and `iptables -S`. Remediation consolidates on one tool.

Dynamic set abuse. A rule that automatically adds addresses can be abused to block legitimate clients. Detection uses `nft list set` to inspect membership and `nft get element`. Remediation uses timeouts and rate limits.

> [!warning]+ Authorized practice only
> Apply nftables rules in a disposable VM on a private lab network such as `192.168.56.0/24`. Keep console access when changing remote rules. Do not use dynamic blocking rules against addresses outside your lab.

### Detection of tampering

```bash
sudo auditctl -w /usr/sbin/nft -p x -k firewall_change
sudo auditctl -w /etc/nftables.conf -p wa -k firewall_change
sudo nft monitor
sudo ausearch -k firewall_change -i
```

`nft monitor` shows live netlink events. Unexpected events on a stable host indicate configuration drift or intrusion.

## Practical: using the nft command

Commands assume Ubuntu 24.04 with `nftables` installed, which is the default. Install if needed:

```bash
sudo apt-get install -y nftables
```

### Inspect the live ruleset

```bash
sudo nft list ruleset
sudo nft list tables
sudo nft list chains
sudo nft list table inet labfilter
```

Purpose: read the running configuration from the kernel. `nft list ruleset` is the authoritative check. No special privilege is needed to list rules on most systems, though some kernels restrict it.

Common error: the command reports `Permission denied` in hardened containers. Use a privileged lab VM.

### Check syntax without applying

```bash
sudo nft -c -f /etc/nftables.conf
```

The `-c` flag checks syntax only and makes no changes. Use it before every load.

### Load a ruleset atomically

```bash
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
```

Expected result: the new rules appear in the kernel. If the file has an error, the previous ruleset remains.

### Build a rule interactively

```bash
sudo nft add table inet labdemo
sudo nft add chain inet labdemo input \
  '{ type filter hook input priority filter ; policy drop ; }'
sudo nft add rule inet labdemo input ct state established,related accept
sudo nft add rule inet labdemo input iif "lo" accept
sudo nft add rule inet labdemo input tcp dport 22 counter accept
sudo nft list table inet labdemo
```

Each `add` creates one object. The chain expression uses braces and semicolons as shell-level syntax, which is correct for `nft` but must not appear inside Mermaid labels. `counter` attaches statistics to the SSH rule.

Verify counters with:

```bash
sudo nft list ruleset -c
```

Connect from another lab host and watch the counter increase.

Remove the demonstration table:

```bash
sudo nft delete table inet labdemo
```

### Work with named sets

```bash
sudo nft add set inet labdemo labhosts '{ type ipv4_addr ; }'
sudo nft add element inet labdemo labhosts '{ 192.168.56.1, 192.168.56.2 }'
sudo nft list set inet labdemo labhosts
sudo nft delete element inet labdemo labhosts '{ 192.168.56.2 }'
```

Purpose: create a reusable address set, add two lab addresses, list them, then remove one. Sets avoid writing one rule per address.

### Test and troubleshoot a drop

```bash
sudo nft add rule inet labdemo input log prefix "labdrop " drop
sudo journalctl -k | grep labdrop
```

The `log` expression writes dropped packets to the kernel log. Use `journalctl -f -k` for a live view. Rate limit logging in any environment with real traffic.

Common errors: a missing comma between expressions, a quoted interface name written without quotes, a set referenced before it is created, and a base chain declared with an unknown hook name.

### Persist rules across reboot

On Debian and Ubuntu, enable the service and place the ruleset in the default file:

```bash
sudo systemctl enable nftables
sudo nft list ruleset > /tmp/my-ruleset.nft
sudo cp /tmp/my-ruleset.nft /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf
```

Purpose: export the live ruleset, install it as the boot configuration, and validate it. Review the exported file before trusting it, because it includes all current rules including ones inserted by other software.

## Advanced: automation, integration, and performance

nftables integrates with configuration management through full-file deployment. An Ansible task can copy a reviewed ruleset and reload the service idempotently. Because loading is atomic, a failed deploy does not leave a half-configured firewall.

Monitoring can use counters exported with `nft list ruleset -c` and parsed by a script. A simple Bash check for unexpected rule changes is:

```bash
sudo nft list ruleset | sha256sum
```

Compare the hash with a known-good baseline stored securely. A change triggers investigation.

Performance considerations favour sets over long rule lists, early `ct state established,related accept`, and limited logging. Large dynamic sets with frequent updates can be expensive. Use `nft --debug=netlink` to inspect generated bytecode when diagnosing unexpected behaviour.

> [!note]+ Distribution differences
> Debian and Ubuntu use nftables as the default backend and normally expose it through `ufw`. Fedora and RHEL-family systems also use nftables underneath but expose it through `firewalld`, which writes nftables rules from zone definitions. Editing `/etc/nftables.conf` on a Fedora host with firewalld active may be overwritten. Use `firewall-cmd` there or stop firewalld deliberately in a lab.

## Summary

nftables is the current Linux packet filtering framework, configured with the `nft` command. Its objects are tables, chains, rules, sets, and maps. Chains attach to [[Netfilter]] hooks with a type and priority, and rules combine expressions with verdicts. Use the `inet` family to handle IPv4 and IPv6 together, prefer named sets for efficient matching, validate with `nft -c -f`, load atomically with `nft -f`, and verify with `nft list ruleset`. Watch for wrong hooks, accept policies, rule ordering errors, conflicts with iptables compatibility layers, and dynamic set abuse. Keep all tests on isolated lab networks.

## Worked example: build a ruleset from a checklist

A reviewed ruleset is easier to trust than a collection of ad hoc commands. Use this checklist on a lab host with one management subnet and one public service.

1. Decide defaults: drop inbound and forwarded traffic, allow outbound.
2. Allow loopback and established connections before specific service rules.
3. Drop invalid packets early.
4. Add service exceptions with the narrowest source range possible.
5. Add a rate-limited log rule before the final drop.
6. Validate, load atomically, and verify from two sources.

The resulting file:

```nft
table inet labhost {
    chain input {
        type filter hook input priority filter
        policy drop
        ct state invalid drop
        ct state established,related accept
        iif "lo" accept
        ip saddr 192.168.56.0/24 tcp dport 22 accept
        tcp dport 443 accept
        limit rate 5/minute log prefix "labdrop " drop
    }

    chain forward {
        type filter hook forward priority filter
        policy drop
    }

    chain output {
        type filter hook output priority filter
        policy accept
    }
}
```

Validate and load:

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
```

Then verify with an authorized scan from another lab VM:

```bash
nmap -sT -Pn -p 22,80,443 192.168.56.10
```

Expected result: 443 open, 22 reachable only from the allowed subnet, and 80 filtered. Use counters to explain any discrepancy:

```bash
sudo nft list ruleset -c
```

## Troubleshooting nftables rulesets

A rule has zero counter hits. Check the chain hook, family, and rule order. A rule placed after an earlier accept for the same traffic is unreachable.

Loading fails with a syntax error. Run `nft -c -f` to locate the problem before changing the live ruleset. Common mistakes include a missing comma, an unquoted interface name, and a set referenced before it is declared.

The ruleset disappears after reboot. Enable the service with `sudo systemctl enable nftables` and confirm that `/etc/nftables.conf` contains the intended rules. On Fedora with firewalld active, the file may be replaced; use `firewall-cmd` instead.

IPv6 remains reachable. Use the `inet` family or maintain a parallel `ip6` table. An `ip` table handles IPv4 only.

> [!note]+ Distribution differences
> Debian and Ubuntu expose nftables directly and often through ufw. Fedora and RHEL also use nftables under firewalld, where zone configuration is the supported interface. Editing `/etc/nftables.conf` on a firewalld-managed host may be overwritten during a reload.

## Comparison of rule constructs

| Construct | Use case | Benefit |
|---|---|---|
| Base chain | Attach rules to a hook | Defines default policy |
| Regular chain | Group related checks | Reusable via jump |
| Named set | Many addresses or ports | Fast lookup, compact rules |
| Map | Key to action or value | Avoids many similar rules |
| Counter | Verification and accounting | Proves a rule is matched |
| Meter | Rate tracking | Enables simple rate limits |

Prefer sets and maps once a ruleset grows beyond a handful of rules. They reduce both configuration size and evaluation cost.

## References

- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — Netfilter Project, current. Accessed 2026-11-25.
- [nft man page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [nftables man page](https://man7.org/linux/man-pages/man5/nftables.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Debian nftables documentation](https://wiki.debian.org/nftables) — Debian Project, current. Accessed 2026-11-25.
- [Red Hat getting started with nftables](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/getting-started-with-nftables) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Netfilter project documentation](https://www.netfilter.org/documentation/) — Netfilter Project, current. Accessed 2026-11-25.
- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/ufw/) — Canonical, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1562.004 Disable or Modify System Firewall](https://attack.mitre.org/techniques/T1562/004/) — MITRE, current. Accessed 2026-11-25.
