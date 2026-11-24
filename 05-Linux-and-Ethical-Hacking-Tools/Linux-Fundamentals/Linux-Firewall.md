---
title: Linux Firewall
aliases:
  - Linux firewall concepts
  - host-based firewall
tags:
  - linux
  - security
  - networking
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Firewall

> [!info]+ Key idea
> A Linux firewall is a set of rules the kernel applies to packets as they enter, leave, or pass through the host. It is built on the Netfilter framework, and its practical value comes from a clear default policy: drop everything that is not explicitly needed, then verify the live rules rather than trusting a configuration file.

## Fundamentals: what a host firewall does

A firewall decides which network traffic may pass. On Linux it operates inside the kernel and is configured with user-space tools. It can protect the host itself, such as a server allowing only SSH and HTTPS, or it can forward and filter traffic for other machines, such as a gateway or a Kubernetes node.

Three ideas are worth learning first.

A default policy defines what happens to traffic that matches no rule. A default-deny policy drops unmatched packets; a default-allow policy accepts them. Default-deny is safer because new services do not automatically become reachable.

Stateful inspection means tracking connections rather than judging each packet in isolation. A stateful firewall knows that an outgoing HTTP request creates an expected reply, so it allows reply packets without a separate inbound rule. Linux implements this through connection tracking, abbreviated conntrack.

Rule order matters. Rules are evaluated from top to bottom, and the first matching verdict usually wins. A broad accept rule placed before a specific drop rule makes the drop ineffective.

> [!important]+ A firewall is one control, not a complete defence
> Firewalls do not inspect application content, authenticate users, or patch vulnerable services. An exposed SSH service with a weak password is still weak behind a correctly configured firewall. Use firewalls alongside patching, strong authentication, [[SSH-Hardening-Linux]], and [[Audit-Framework]].

## Technical internals: where filtering happens

The kernel's packet filtering framework is [[Netfilter]]. It defines hook points in the network stack where rules are evaluated. The main hooks are `PREROUTING`, `INPUT`, `FORWARD`, `OUTPUT`, and `POSTROUTING`.

- `PREROUTING` runs before a routing decision, so it can alter destination addresses for port forwarding or transparent proxies.
- `INPUT` handles packets destined for the local host.
- `FORWARD` handles packets being routed through the host to another machine.
- `OUTPUT` handles locally generated packets.
- `POSTROUTING` runs after routing, commonly used for source address translation.

The simplified host view is:

```mermaid
flowchart TD
    A["Packet arrives on interface"] --> B["PREROUTING hook"]
    B --> C["Routing decision"]
    C -->|"Destination is local"| D["INPUT hook"]
    D --> E["Local application socket"]
    C -->|"Destination is remote"| F["FORWARD hook"]
    F --> G["POSTROUTING hook"]
    H["Local application sends"] --> I["OUTPUT hook"]
    I --> J["Routing decision"]
    J --> G
```

Read this diagram alongside the more detailed one in [[Netfilter]], which includes connection tracking and NAT ordering. The practical point here is that inbound traffic to the host passes `INPUT`, forwarded traffic passes `FORWARD`, and outbound traffic passes `OUTPUT`. A rule in the wrong chain has no effect.

### User interfaces

Several tools write rules into the same kernel framework:

- `nftables` is the modern general-purpose firewall tool, using the `nft` command. It is the recommended choice on current distributions. See [[nftables]].
- `iptables` is the older tool, still widely deployed and often used by container runtimes. See [[iptables]].
- `ufw`, short for Uncomplicated Firewall, is a Debian and Ubuntu front end that generates nftables or iptables rules.
- `firewalld` is the default front end on RHEL, Fedora, and CentOS, using zones and runtime and permanent configurations.
- Container runtimes insert their own chains, which can interact with host rules in surprising ways.

> [!note]+ Distribution differences
> Ubuntu 24.04 and Kali 2025.x normally ship `ufw` with nftables backend and no active rules by default. Fedora and RHEL-family systems normally run `firewalld`, which applies a zone-based default configuration. Running `ufw status` on Fedora shows the tool is inactive because `firewalld` owns the firewall. Check both the front end and the kernel rules with `nft list ruleset`.

### Connection tracking

The conntrack subsystem records connection state as `NEW`, `ESTABLISHED`, `RELATED`, `INVALID`, or `UNTRACKED`. A minimal stateful policy accepts `ESTABLISHED` and `RELATED` packets, then accepts `NEW` packets only on intended ports.

Inspect the table in a lab:

```bash
sudo conntrack -L | head -n 20
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
```

`conntrack -L` lists tracked connections; install it with `sudo apt-get install -y conntrack` if absent. If the count approaches the maximum, new connections are dropped, which is a denial-of-service condition called conntrack table exhaustion.

## Security analysis: attack surface and failure modes

Common firewall failures include the following.

Default allow with no rules. Detection uses `sudo nft list ruleset` and `sudo iptables -S`. An empty ruleset with a default accept policy means every listening service is exposed. Remediation is a default-deny input policy with explicit exceptions.

Rules stored but not applied. A configuration file may be edited while the runtime rules stay unchanged. Detection compares `ufw status` with `/etc/ufw/`, or `firewall-cmd --list-all` with `--permanent --list-all`. Remediation reloads the front end.

Broad accept rules from automation. A rule such as `iptables -A INPUT -p tcp --dport 22 -j ACCEPT` with no source restriction exposes SSH globally. Detection is rule review. Remediation limits the source to a management subnet.

Forward chains left open on a gateway. Detection uses `sudo nft list chain inet filter forward` and checking `net.ipv4.ip_forward`. Remediation applies explicit source and destination constraints.

Docker bypassing host rules. Docker inserts chains into the `FORWARD` path and may publish ports with iptables rules that bypass `ufw`. This is a well-known configuration trap. Detection uses `sudo iptables -S DOCKER-USER` and testing from an external lab address. Remediation places explicit drops in the `DOCKER-USER` chain, which Docker preserves.

Conntrack exhaustion. Detection uses `nf_conntrack_count` versus `nf_conntrack_max` and `dmesg` messages about table full. Remediation raises the limit carefully, drops invalid packets early, and investigates the source of the flood.

> [!warning]+ Authorized practice only
> Test firewall changes in a local virtual machine on an isolated network such as `192.168.56.0/24`. Keep a console session available because a wrong rule can cut your own SSH connection. Never test port scans or bypass techniques against public systems or networks you do not own.

### Detection of firewall tampering

Audit rules can watch the tools that change rules:

```bash
sudo auditctl -w /usr/sbin/nft -p x -k firewall_change
sudo auditctl -w /usr/sbin/iptables -p x -k firewall_change
sudo auditctl -w /etc/ufw/ -p wa -k firewall_change
sudo ausearch -k firewall_change -i
```

Unexpected execution of these binaries is a strong indicator of tampering or misconfiguration.

## Practical: configuring and verifying a lab firewall

The examples use Ubuntu 24.04 with `ufw` and `nft`, and note Fedora equivalents.

### Inspect the live state first

```bash
sudo nft list ruleset
sudo iptables -S
sudo ufw status verbose
```

`nft list ruleset` prints all tables and chains from the kernel. `iptables -S` prints iptables rules in a format suitable for reuse. `ufw status verbose` shows the front-end state, default policy, and logging setting. If these three views disagree, the kernel view is authoritative.

### Apply a minimal default-deny policy with ufw

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status numbered
```

Purpose: deny inbound traffic by default, allow outbound traffic, permit SSH only from the lab management subnet, permit HTTPS from anywhere, then enable the firewall. `ufw status numbered` shows rule numbers for later deletion.

Common error: enabling ufw over SSH without first allowing the current source address locks you out. Use a console or allow the address before enabling.

Clean up the lab rules with:

```bash
sudo ufw delete 1
sudo ufw disable
```

### Apply the same idea with nftables directly

```bash
sudo nft add table inet labfilter
sudo nft add chain inet labfilter input '{ type filter hook input priority 0 ; policy drop ; }'
sudo nft add rule inet labfilter input ct state established,related accept
sudo nft add rule inet labfilter input iif lo accept
sudo nft add rule inet labfilter input ip saddr 192.168.56.0/24 tcp dport 22 accept
sudo nft add rule inet labfilter input tcp dport 443 accept
sudo nft list ruleset
```

Each command builds one part of the ruleset. The `inet` family handles IPv4 and IPv6 together. The chain declaration sets the hook to `input` with a drop policy. `ct state established,related accept` permits reply traffic. `iif lo accept` permits loopback. The final two rules allow SSH from the lab subnet and HTTPS from anywhere.

> [!warning]+ Mermaid note about semicolons
> The semicolon inside the nft chain expression above is correct shell syntax, but semicolons must never appear inside Mermaid node labels. Keep the two contexts separate.

Remove the demonstration table with:

```bash
sudo nft delete table inet labfilter
```

### Verify from another lab host

```bash
nmap -sT -Pn -p 22,80,443 192.168.56.10
```

This is an authorized scan of a lab VM on a private network. Expected result: port 443 is open, port 22 is filtered or closed from a source outside the allowed subnet, and port 80 is filtered. Use the practical Nmap guidance in `Scanning-and-Enumeration/Nmap/` for scan options.

### Fedora equivalent with firewalld

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.56.0/24" port port="22" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Purpose: remove the global SSH service and replace it with a source-restricted rich rule. Do this from a console or with the management address still permitted.

## Advanced: automation, logging, and trade-offs

Firewall rules can be managed with Ansible or a small Bash script that applies a reviewed ruleset from a file:

```bash
sudo nft -f /etc/nftables.conf
sudo nft list ruleset > /tmp/ruleset-before.txt
diff -u /tmp/ruleset-before.txt /etc/nftables.conf
```

`nft -f` loads a ruleset file atomically, which avoids the temporary gaps that sequential `nft add` commands create. Diff the live ruleset against the intended file during audit.

Logging dropped packets helps tuning but can flood disks:

```bash
sudo nft add rule inet labfilter input ct state invalid log prefix "lab-invalid " drop
sudo journalctl -k | grep 'lab-invalid'
```

Use rate limiting in production, for example `limit rate 5/minute`, to avoid log volume attacks.

Trade-offs deserve attention. Default-deny reduces exposure but breaks services that were implicitly reachable. Strict source restrictions complicate remote administration. Connection tracking consumes memory and can be exhausted. Container-generated rules can conflict with host rules. Every firewall change should be tested from at least two source addresses and verified against the live kernel ruleset.

## Summary

A Linux firewall applies kernel rules at Netfilter hooks to control traffic entering, leaving, or crossing the host. Understand the five hooks, the direction of traffic, and connection tracking before writing rules. Prefer default-deny with explicit exceptions, verify with `nft list ruleset` and `iptables -S`, and remember that front ends such as `ufw` and `firewalld` are only configuration layers over the same kernel framework. Watch for rules that are configured but not applied, broad source ranges, exposed Docker ports, and conntrack exhaustion. Test only on isolated lab networks and keep console access while changing remote firewall rules.

## Worked example: from inventory to verified policy

A disciplined firewall change follows four steps: inventory, design, apply, verify. The example below uses a lab server that runs SSH for a management subnet and HTTPS for everyone.

Step one, inventory what is actually listening:

```bash
sudo ss -tulpen
sudo nft list ruleset
sudo iptables -S
```

Step two, design the smallest policy that matches the inventory. Every listening service without a documented need becomes a candidate for removal rather than a firewall exception.

Step three, apply the rules with a console session available:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Step four, verify from two sources:

```bash
sudo ufw status verbose
sudo nft list ruleset | head -n 40
nmap -sT -Pn -p 22,80,443 192.168.56.10
```

The scan is an authorized test of the lab VM. Expected result: 443 open, 22 reachable only from the management subnet, and 80 filtered. If the scan disagrees with the rules, inspect counters and chain order rather than assuming the tool is wrong.

### Verify the Docker interaction

Publish a lab container port and test again:

```bash
docker run -d --name labweb -p 8080:80 nginx:alpine
nmap -sT -Pn -p 8080 192.168.56.10
sudo iptables -S DOCKER-USER
```

If port 8080 is reachable from an address outside the intended subnet despite ufw, Docker has inserted an accepting rule. Add a rule to `DOCKER-USER` as described earlier and retest. Remove the container with `docker rm -f labweb`.

## Troubleshooting firewall problems

A rule is present but has zero counters. Likely causes are a wrong hook, a wrong address family, or a broad accept rule earlier in the chain. Use `nft monitor trace` or `iptables -L -v` to find where the packet is accepted.

A service is unreachable from every source. Check whether the default policy is drop and whether a corresponding accept rule exists. Check the service itself with `ss -tulpen` and a local `curl` before blaming the firewall.

Remote SSH stops working after a change. Use console access to allow the management address and reload. This is why the management rule should be added before enabling a default-deny policy.

IPv6 remains reachable. Check `ip6tables -S` or the `inet` family in nftables. Maintaining only IPv4 rules leaves half the address space unprotected on a dual-stack host.

> [!tip]+ Make the kernel the source of truth
> When front-end tools disagree, trust `nft list ruleset` and `iptables -S`. They read the live kernel state.

A final health check before closing a change record:

```bash
sudo nft list ruleset | wc -l
sudo iptables -S | grep '^-P'
sudo ufw status verbose | head -n 6
sudo journalctl -k --since '-1 hour' | grep -i -E 'DROP|filter' | head -n 10
```

Purpose: confirm that rules exist, record default policies, show the front-end view, and sample kernel log evidence. A zero-line ruleset on a host expected to be filtered is a finding, not an empty result.

## Comparison of firewall front ends

| Tool | Typical distribution | Strength | Limitation |
|---|---|---|---|
| nftables | Debian, Ubuntu, Fedora underneath | One syntax, atomic rulesets | Steeper learning curve |
| iptables | Legacy systems, containers | Widely known, huge ecosystem | Linear evaluation, separate tools |
| ufw | Ubuntu, Debian | Simple commands | Limited advanced features |
| firewalld | RHEL, Fedora | Zones and runtime and permanent states | Zone concepts take time to learn |

All four program the same [[Netfilter]] hooks. Choose one primary tool per host to avoid conflicting rules.

## References

- [Netfilter documentation](https://www.netfilter.org/documentation/) — Netfilter Project, current. Accessed 2026-11-25.
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — Netfilter Project, current. Accessed 2026-11-25.
- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/ufw/) — Canonical, current. Accessed 2026-11-25.
- [Red Hat firewalld documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/using-firewalld-to-manage-firewall-rules) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Docker and ufw interaction documentation](https://docs.docker.com/engine/network/packet-filtering-firewalls/) — Docker, current. Accessed 2026-11-25.
- [conntrack-tools documentation](https://wiki.nftables.org/wiki-nftables/index.php/Conntrack-tools) — Netfilter Project, current. Accessed 2026-11-25.
- [NIST SP 800-41 Rev 1 Guidelines on Firewalls](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — NIST, 2009. Accessed 2026-11-25.
- [MITRE ATT&CK T1562.004 Impair Defenses Disable or Modify System Firewall](https://attack.mitre.org/techniques/T1562/004/) — MITRE, current. Accessed 2026-11-25.
