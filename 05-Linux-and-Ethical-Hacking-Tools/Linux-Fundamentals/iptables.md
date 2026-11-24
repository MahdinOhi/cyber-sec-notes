---
title: iptables
aliases:
  - iptables firewall
  - iptables rules
tags:
  - linux
  - security
  - firewall
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# iptables

> [!info]+ Key idea
> iptables is the long-standing user-space tool for configuring Linux packet filtering through [[Netfilter]]. It organizes rules into tables and chains attached to hooks, and although [[nftables]] is now the default on modern distributions, iptables remains important because container runtimes and older systems still program its rules directly.

## Fundamentals: tables, chains, and rules

iptables was introduced with the 2.4 kernel and dominated Linux firewall configuration for two decades. It is still preinstalled on many images and is heavily used by Docker, Kubernetes components, and legacy infrastructure.

Its structure has three levels:

- A table groups rules by purpose. The built-in tables are `filter`, `nat`, `mangle`, `raw`, and `security`.
- A chain is a list of rules. Built-in chains correspond to Netfilter hooks, and user-defined chains can be reached with `jump`.
- A rule consists of match conditions and a target, which is the verdict or action.

The built-in chain mapping is:

| Table | Chains |
|---|---|
| filter | INPUT, FORWARD, OUTPUT |
| nat | PREROUTING, INPUT, OUTPUT, POSTROUTING |
| mangle | PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING |
| raw | PREROUTING, OUTPUT |
| security | INPUT, FORWARD, OUTPUT |

Related commands exist for other address families: `ip6tables` for IPv6, `arptables` for ARP, and `ebtables` for Ethernet bridges. On current systems these are usually compatibility wrappers around nftables.

> [!important]+ iptables is a configuration interface, not the enforcement engine
> Rules written with iptables are compiled into the same kernel framework used by nftables. Two tools can therefore modify the same live ruleset. Always inspect both with `iptables -S` and `nft list ruleset` before concluding what a host enforces.

## Technical internals: rule evaluation and extensions

### Rule order and targets

Rules are evaluated from top to bottom within a chain. The first matching rule determines the target, unless the target is a non-terminating action such as `LOG` or a jump to a user chain.

Common targets include:

- `ACCEPT` allows the packet.
- `DROP` silently discards it.
- `REJECT` discards it and sends an error response.
- `LOG` writes a kernel log entry and continues evaluation.
- `RETURN` returns from a user-defined chain to the caller.
- `SNAT` and `MASQUERADE` rewrite the source address in the `nat` table.
- `DNAT` rewrites the destination address.
- `REDIRECT` maps a destination to the local host.
- `MARK` attaches a firewall mark used by policy routing.
- `NFQUEUE` passes the packet to user space for inspection.

A common mistake is placing a `LOG` rule after a terminating `DROP`, which means the log never fires.

### Connection tracking matches

The `-m conntrack` module matches connection states. A minimal stateful policy uses:

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
```

The older `-m state --state` syntax still works but is deprecated in favour of `conntrack`. Prefer the current form in new documentation.

### Rule numbering and counters

`iptables -L -n -v --line-numbers` shows packet and byte counters plus numeric rule positions. Counters are essential for proving that a rule is being hit. `iptables -Z` resets them.

### Backend variants

On Ubuntu 24.04, `iptables --version` typically reports an `nf_tables` backend. The legacy backend can be selected with `iptables-legacy` where installed. Mixing legacy and nft backends on one host creates two independent rulesets, which is confusing and dangerous. Check the backend before writing rules.

```bash
iptables --version
sudo update-alternatives --config iptables
```

## Security analysis: failure modes and bypass

Frequent iptables problems include the following.

Default ACCEPT policy. A chain with no matching rule and an ACCEPT policy allows everything. Detection uses `iptables -S` to see the `-P` policy lines. Remediation sets a DROP policy after allowing SSH from the management address.

Rules added in the wrong order. `iptables -A` appends; `iptables -I` inserts at the top. A broad accept appended before a later drop means the drop never applies. Detection uses `iptables -L -n -v --line-numbers`. Remediation inserts specific rules with `-I INPUT 3`.

Docker publishing ports despite ufw. Docker inserts rules into the `FORWARD` chain and its own `DOCKER` chain. A ufw default-deny policy can be bypassed for published container ports. Detection uses `sudo iptables -S DOCKER-USER` and `sudo iptables -L FORWARD -n -v`. Remediation adds explicit drops to `DOCKER-USER`, which Docker preserves across restarts.

Conntrack table exhaustion. Detection uses `cat /proc/sys/net/netfilter/nf_conntrack_count` versus `nf_conntrack_max`. Remediation drops invalid packets early and raises the limit within memory budget.

IPv6 left unprotected. An iptables ruleset does nothing for IPv6 traffic. Detection uses `sudo ip6tables -S`. Remediation maintains parallel rules or migrates to an `inet` table in nftables.

Runtime tampering. Detection uses audit watches on the iptables binary and config files. Remediation removes `CAP_NET_ADMIN` from processes that do not need it.

> [!warning]+ Authorized practice only
> Apply iptables rules only in a disposable VM on a private network such as `192.168.56.0/24`. Keep console access while changing remote rules, because setting an input policy to DROP before allowing your management address will terminate SSH. Do not scan or probe hosts outside your lab.

### Detection and remediation commands

```bash
sudo auditctl -w /usr/sbin/iptables -p x -k firewall_change
sudo auditctl -w /etc/iptables/ -p wa -k firewall_change
sudo ausearch -k firewall_change -i
```

 Review any unexpected execution of rule-changing tools as a potential intrusion signal.

## Practical: inspecting and writing iptables rules

Commands assume Ubuntu 24.04 with the nft backend unless noted.

### Inspect the effective ruleset

```bash
sudo iptables -S
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -S
sudo ip6tables -S
```

Purpose: print all rules in a reusable format and a verbose view with counters. `iptables -S` output looks like `-P INPUT ACCEPT` and `-A INPUT -p tcp --dport 22 -j ACCEPT`. An empty ruleset with ACCEPT policies means no filtering.

Common error: forgetting `-t nat` when looking for NAT rules. The default table is `filter`.

### Apply a lab default-deny policy

```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -p tcp -s 192.168.56.0/24 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -S
```

Read the commands in order. Policies are set first, then loopback and established traffic are allowed, invalid traffic is dropped, and two service exceptions are added. The final command verifies the result.

Common error: applying the DROP policy before adding the management SSH rule. Always add your own access rule first when connected remotely.

Clean up the lab rules with:

```bash
sudo iptables -F
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -S
```

`-F` flushes all chains in the filter table.

### Log dropped packets

```bash
sudo iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables-drop "
sudo iptables -A INPUT -j DROP
sudo journalctl -k | grep 'iptables-drop'
```

The `limit` module caps log rate to five per minute. Logging without a limit can fill disks during a flood.

### Add a DNAT port forward

```bash
sudo sysctl net.ipv4.ip_forward
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.56.20:80
sudo iptables -t nat -A POSTROUTING -d 192.168.56.20 -j MASQUERADE
sudo iptables -t nat -S
```

Purpose: forward inbound TCP port 8080 to an internal lab host on port 80. `DNAT` runs at `PREROUTING` before routing; `MASQUERADE` runs at `POSTROUTING` and rewrites the source so replies return through this host. `net.ipv4.ip_forward` must be `1` for forwarding to work.

### Protect Docker-published ports

```bash
sudo iptables -S DOCKER-USER
sudo iptables -I DOCKER-USER -i eth0 ! -s 192.168.56.0/24 -j DROP
```

Purpose: drop traffic from outside the lab subnet before Docker's published-port rules accept it. `DOCKER-USER` is evaluated before Docker's generated chains and is preserved by the runtime.

> [!tip]+ Verify from a second host
> Firewall rules can look correct and still fail because of hook order or a competing chain. Test with an authorized scan from another lab VM, for example `nmap -sT -Pn -p 22,443,8080 192.168.56.10`, and compare the result with the rule counters.

## Advanced: migration to nftables and automation

nftables provides translation tools for existing iptables rules:

```bash
sudo iptables-save > /tmp/iptables.rules
sudo iptables-restore-translate -f /tmp/iptables.rules > /tmp/translated.nft
sudo nft -c -f /tmp/translated.nft
```

`iptables-save` exports rules; `iptables-restore-translate` converts them to nftables syntax; `nft -c` checks the result without applying it. Review the output manually, because translated rulesets are verbose and may include redundant chains.

Automation inventory script:

```bash
sudo iptables -S | grep '^-P'
sudo iptables -L INPUT -n -v --line-numbers | head -n 20
```

This shows policies and the first part of the input chain. Compare with a known-good baseline to detect drift.

### Performance and limits

iptables rules are evaluated linearly, so long chains cost more CPU per packet. Use ipsets for large address lists:

```bash
sudo ipset create labblock hash:ip
sudo ipset add labblock 192.168.56.99
sudo iptables -I INPUT -m set --match-set labblock src -j DROP
```

`ipset` stores addresses in a hashed structure and is referenced from a single iptables rule. This scales far better than thousands of individual rules.

## Summary

iptables configures Netfilter through tables, chains, and ordered rules with targets such as ACCEPT, DROP, LOG, DNAT, and MASQUERADE. Check the effective state with `iptables -S` and verbose counters with `iptables -L -n -v --line-numbers`, and remember that IPv6 needs `ip6tables` or an inet ruleset in nftables. Default-deny policies must be applied only after allowing management access. Watch for rule order mistakes, Docker interactions, conntrack exhaustion, and unprotected IPv6. On modern systems verify both iptables and nftables state, and plan migration with `iptables-restore-translate`.

## Worked example: build and verify a filter policy

This exercise builds a small policy on a lab VM and verifies it from a second host. Keep a console session open throughout.

Start from a known state and confirm it:

```bash
sudo iptables -F
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -S
```

Apply the rules in the correct order:

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -p tcp -s 192.168.56.0/24 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -j LOG --log-prefix 'lab-final-drop '
sudo iptables -A INPUT -j DROP
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -L INPUT -n -v --line-numbers
```

Interpretation: loopback and established traffic are allowed first, invalid packets are dropped, then two service exceptions, then a log and final drop. Setting the policy to DROP last avoids a window where your own session is cut off.

Verify from another lab host:

```bash
nmap -sT -Pn -p 22,80,443 192.168.56.10
sudo iptables -L INPUT -n -v --line-numbers
```

The counters show which rules matched. If the scan result contradicts the rules, inspect the `DOCKER-USER` and `FORWARD` chains as well.

Clean up:

```bash
sudo iptables -F
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
```

## Troubleshooting iptables rules

Rules vanish after reboot. iptables runtime rules are not persistent by default. On Debian-family systems install `iptables-persistent` and save with `netfilter-persistent save`; on RHEL-family systems use `iptables-save > /etc/sysconfig/iptables`.

A rule does not match because of the interface name. Verify with `ip link show` and remember that `INPUT` rules use `-i` while `OUTPUT` rules use `-o`.

The wrong table is being inspected. Use `-t nat`, `-t mangle`, or `-t raw` as needed. The default is `filter`.

A DROP rule appears after an ACCEPT rule and never fires. Use `--line-numbers` and insert with `-I INPUT 3` rather than appending.

IPv6 traffic is unaffected. Maintain `ip6tables -S` rules or migrate to an `inet` table in [[nftables]].

> [!warning]+ Remote lockout risk
> Setting `-P INPUT DROP` before allowing your management address will end the SSH session. Add the exception first, keep a console open, and verify with `sshd -T` and a second connection before disconnecting.

## Comparison of iptables and nftables

| Aspect | iptables | nftables |
|---|---|---|
| Address families | Separate commands | Unified `inet` family |
| Updates | Rule by rule | Atomic ruleset load |
| Data structures | Linear chains | Sets and maps |
| Syntax | Many extensions | Single consistent language |
| Current role | Containers and legacy | Default on modern distributions |

Both program [[Netfilter]], so a host can have rules from both. Inspect both with `iptables -S` and `nft list ruleset` before concluding that a host is unfiltered.

## Common mistakes checklist

- Appending a broad accept rule before a specific drop rule and wondering why the drop never matches.
- Setting a DROP policy before adding a management exception, which ends the remote session.
- Inspecting the default `filter` table when the relevant rule is in `nat`, `mangle`, or `raw`.
- Maintaining IPv4 rules only, leaving IPv6 traffic unfiltered.
- Expecting runtime rules to persist across reboot without `iptables-persistent` or an equivalent mechanism.
- Assuming ufw controls Docker-published ports. The `DOCKER-USER` chain must be used explicitly.

A compact state check:

```bash
iptables --version
sudo iptables -S | grep '^-P'
sudo ip6tables -S | grep '^-P'
sudo iptables -L INPUT -n -v --line-numbers | head -n 15
```

Purpose: identify the backend, show policies for both address families, and display live counters for the input chain. Record this output with each firewall change.

### Where to go next

Read [[Netfilter]] for hook order and packet flow, then [[nftables]] for the modern ruleset syntax. The three notes describe the same kernel framework from different angles: concepts, legacy interface, and current interface.

## Final assessment notes

A firewall review is incomplete without evidence from three places: the policy output from `iptables -S`, the counters from `iptables -L -n -v`, and a connectivity test from a second lab host. Rules without counters may be correct but unused, which usually means they target the wrong hook or interface. Counters that increase on an unexpected rule reveal traffic paths the rule author did not anticipate.

Record the backend string from `iptables --version` in the report, because the same command syntax can program different kernel paths on different releases. If IPv6 is enabled on the host, include `ip6tables -S` output. An assessment that mentions only IPv4 rules leaves a real gap on a dual-stack system. Finally, note any container runtime present, since it will have inserted chains that are part of the effective policy whether or not they were intentionally configured.

## References

- [iptables man page](https://man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [iptables extension documentation](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Netfilter project documentation](https://www.netfilter.org/documentation/) — Netfilter Project, current. Accessed 2026-11-25.
- [nftables migration guide](https://wiki.nftables.org/wiki-nftables/index.php/Moving_from_iptables_to_nftables) — Netfilter Project, current. Accessed 2026-11-25.
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/) — Docker, current. Accessed 2026-11-25.
- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/ufw/) — Canonical, current. Accessed 2026-11-25.
- [ipset documentation](http://ipset.netfilter.org/ipset.man.html) — Netfilter Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1562.004 Disable or Modify System Firewall](https://attack.mitre.org/techniques/T1562/004/) — MITRE, current. Accessed 2026-11-25.
