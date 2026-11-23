---
title: Packet Filtering
aliases:
  - Packet Filter Firewalls
  - ACL Packet Filtering
tags:
  - network-security
  - firewalls
  - acl
  - filtering
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Packet Filtering

> [!info]+ Key idea
>
> Packet filtering makes an allow or deny decision for each packet independently, using header fields such as source address, destination address, protocol, and port. It is fast and simple, but it has no memory of connections, which is both its strength and its weakness.

## What packet filtering examines

A packet filter inspects the headers of a packet at Layer 3 and Layer 4. The fields most often used are:

- source IP address (IPv4 header, RFC 791; IPv6 header, RFC 8200);
- destination IP address;
- IP protocol number, which identifies TCP (6), UDP (17), or ICMP (1);
- source and destination port for TCP (RFC 793) and UDP (RFC 768);
- interface or direction the packet arrived on;
- TCP flags such as SYN, ACK, and FIN for finer control.

A firewall or router compares these fields with rules. Each rule is a pattern plus an action. Because only headers are inspected, filtering is fast and can be done in hardware on routers and switches.

## The decision process

```mermaid
flowchart TD
    P["Packet arrives"] --> I["Extract header fields"]
    I --> R1{"Rule 1 matches?"}
    R1 -->|"yes"| A1["Apply rule 1 action"]
    R1 -->|"no"| R2{"Rule 2 matches?"}
    R2 -->|"yes"| A2["Apply rule 2 action"]
    R2 -->|"no"| RN{"More rules?"}
    RN -->|"yes"| R3["Evaluate next rule"]
    RN -->|"no"| D["Implicit deny<br/>drop packet"]
    A1 --> OUT["Forward or drop"]
    A2 --> OUT
    D --> OUT
```

The flow shows first-match evaluation: rules are checked in order and the first match decides. If no rule matches, the implicit default applies, normally deny. This is why rule order is as important as rule content; a broad rule placed first can shadow a narrow rule below it. See [[Firewall-Rule-Ordering]] for a full treatment.

## Packet-level example

Consider a packet with these characteristics:

| Field | Value |
|---|---|
| Source | `10.0.0.50` (user VLAN) |
| Destination | `10.0.30.20` (server VLAN) |
| Protocol | TCP |
| Destination port | 22 (SSH) |
| Flags | SYN (new connection) |

Given this rule set:

1. deny `10.0.0.0/24` to `10.0.30.0/24` TCP 22;
2. permit `10.0.0.0/24` to any TCP 443;
3. implicit deny.

The first rule matches, so the packet is dropped. A second packet to `10.0.30.20` port 443 misses rule 1, matches rule 2, and is forwarded. A third packet from `10.0.0.50` to a DNS server on UDP 53 matches no rule and is dropped by the implicit deny. This is how you test rule logic on paper before typing commands.

## Implementing packet filtering with iptables

`iptables` is the traditional Linux packet filter using the `filter` table and three built-in chains: INPUT for traffic to the host, OUTPUT for traffic from the host, and FORWARD for traffic routed through the host. Assume Ubuntu 24.04; iptables is available but nftables is the modern replacement.

```bash
# Purpose: lab packet-filter rules with iptables (Ubuntu 24.04)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -j ACCEPT
sudo iptables -A FORWARD -s 10.0.0.0/24 -d 10.0.30.20 -p tcp --dport 443 -j ACCEPT
sudo iptables -L -n -v --line-numbers
```

Explanation of the arguments:

- `-P` sets a chain policy; `DROP` is the implicit default.
- `-A` appends a rule to a chain.
- `-i lo` matches the loopback interface so local services keep working.
- `-s` and `-d` match source and destination.
- `-p tcp --dport 22` matches TCP port 22.
- `-j ACCEPT` is the target; `-j DROP` would discard silently.
- `-L -n -v --line-numbers` lists rules numerically with packet counters and line numbers.

Expected output of the final command is a table of chains with policies and rules; the counters show how many packets matched each rule. Generate test traffic and re-run to see counters increase.

> [!warning]+ Access-affecting rule set
>
> Setting `INPUT DROP` before allowing SSH will cut off a remote session. Keep console access, take a snapshot, and roll back with `sudo iptables -F` plus restoring your saved policies. Flush with care: it removes all rules, which may expose the host if no default policy remains. A safer habit is to save first with `sudo iptables-save > ~/rules.backup` and restore with `sudo iptables-restore < ~/rules.backup`.

## Implementing packet filtering with nftables

nftables uses a single `nft` command and a more expressive syntax.

```bash
# Purpose: equivalent packet-filter policy with nftables (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input ip saddr 192.168.56.0/24 tcp dport 22 accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 ip daddr 10.0.30.20 tcp dport 443 accept
sudo nft list ruleset
```

Here the chains are attached to hooks with explicit policies. `iif lo` matches the input interface, `ip saddr` and `ip daddr` match addresses, and `tcp dport` matches the port. `nft list ruleset` shows the active configuration. Rollback with `sudo nft delete table inet filter`.

## Implementing packet filtering with Cisco IOS ACLs

A Cisco standard ACL filters on source address only; an extended ACL filters on source, destination, protocol, and port.

```cisco
! Purpose: permit web traffic from users, deny SSH to servers (Cisco IOS 15.x, lab only)
ip access-list extended LAB-FILTER
 permit tcp 10.0.0.0 0.0.0.255 any eq 443
 deny tcp 10.0.0.0 0.0.0.255 10.0.30.0 0.0.0.255 eq 22
 permit ip any any
!
interface GigabitEthernet0/0
 ip access-group LAB-FILTER in
```

Cisco ACLs use wildcard masks, where `0.0.0.255` means the last octet is ignored, the inverse of a subnet mask. Evaluation is top-down with an implicit deny at the end, so the final `permit ip any any` is needed if other traffic should pass. Verify with `show access-lists LAB-FILTER` and watch the match counters. Rollback: `no ip access-group LAB-FILTER in` on the interface.

> [!warning]+ Access-affecting rule set
>
> Applying an ACL to the interface carrying your management session can disconnect you. Configure one lab interface at a time, keep console access, and use `reload in 5` before committing on real equipment; cancel with `reload cancel` after verification.

## Strengths, weaknesses, and attack surface

Packet filtering is valuable because it is fast, transparent, protocol-independent, and supported by nearly every router. It is weak in specific ways:

- No connection awareness. A stateless filter must explicitly allow reply traffic, often by allowing high-numbered source ports back in, which widens the rule set. [[Stateless-Filtering]] explains this.
- Spoofing. Source addresses can be forged, so rules based only on address can be bypassed. Anti-spoofing rules and state help.
- Fragmentation. Only the first fragment carries ports; later fragments may bypass port checks unless fragmentation is handled explicitly. This is discussed in the fragmentation attack notes.
- No application awareness. A packet filter cannot tell a legitimate HTTP request from an attack over port 80.

Because of these limits, packet filtering is usually combined with stateful inspection. The stateful device still starts with a packet-filter decision for new connections, but then tracks state.

## Verification checklist

1. Write the packet fields for each test case before running commands.
2. Predict the first matching rule and the action.
3. Generate the traffic from a lab host you control.
4. Check rule counters or `show access-lists` counters.
5. Confirm that unmatched traffic hits the default deny.
6. Confirm management access still works and rollback is ready.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
