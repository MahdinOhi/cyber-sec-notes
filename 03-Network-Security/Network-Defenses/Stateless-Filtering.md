---
title: Stateless Filtering
aliases:
  - Stateless Packet Filtering
  - Static Packet Filtering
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

# Stateless Filtering

> [!info]+ Key idea
>
> Stateless filtering decides about each packet using only its header fields, with no memory of previous packets. It is predictable and cheap, but every direction of a conversation must be allowed explicitly, which makes rule sets larger and easier to get wrong.

## What stateless means

A stateless firewall, also called a static packet filter, treats each packet as an independent event. It does not know whether a packet is a reply to an earlier request. This is the original firewall model, implemented in early routers and still available today in Cisco standard and extended ACLs, basic iptables rules, and simple cloud security groups.

The contrast with [[Stateful-Inspection]] is important. A stateful device allows replies automatically because it remembers the connection. A stateless device has no such memory, so the administrator must write rules that permit the return path.

## How reply traffic is handled

Suppose an internal client at `10.0.0.50` opens a connection to a web server at `203.0.113.10:443`. The outbound packet has:

| Field | Outbound packet | Reply packet |
|---|---|---|
| Source | `10.0.0.50:51234` | `203.0.113.10:443` |
| Destination | `203.0.113.10:443` | `10.0.0.50:51234` |
| Protocol | TCP | TCP |

A stateless filter needs rules for both directions:

1. permit `10.0.0.0/24` to any TCP 443 (the request);
2. permit any to `10.0.0.0/24` TCP source port 1024-65535 (the replies).

Rule 2 is the problem. To allow replies, it accepts traffic from any source to high-numbered ports on internal hosts. An attacker can exploit this by sending packets that look like replies, especially if source addresses are spoofed. Choosing a narrow ephemeral range reduces but does not eliminate the exposure.

```mermaid
flowchart LR
    C["Internal client<br/>10.0.0.50:51234"]
    FW["Stateless filter"]
    S["External server<br/>203.0.113.10:443"]
    A["Attacker<br/>spoofed source"]

    C -->|"request allowed by rule 1"| FW
    FW --> S
    S -->|"reply allowed by rule 2"| FW
    FW --> C
    A -.->|"fake reply to high port"| FW
    FW -.->|"also allowed by rule 2"| C
```

The diagram shows the core weakness: rule 2 cannot distinguish a genuine reply from a forged one. A stateful firewall would drop the attacker's packet because no connection entry matches it.

## Where stateless filtering is still used

Despite the limitation, stateless filtering remains common:

- Router ACLs for coarse traffic control and anti-spoofing at network edges.
- Cloud security groups that are effectively stateless or partially stateful depending on provider.
- High-speed links where state-table cost is unacceptable.
- Situations where traffic is inherently one-way or where the return path is controlled elsewhere.
- Simple devices such as switches with ACLs that lack state engines.

It is also a building block inside stateful systems: a stateful firewall still uses stateless rules to decide whether a new connection is allowed.

## Implementation with Cisco IOS ACLs

Cisco router ACLs are stateless. A typical pair of rules allowing internal web access looks like this:

```cisco
! Purpose: stateless ACL pair for internal web access (Cisco IOS 15.x, lab only)
ip access-list extended OUTBOUND-WEB
 permit tcp 10.0.0.0 0.0.0.255 any eq 443
 deny ip any any
!
ip access-list extended INBOUND-REPLIES
 permit tcp any eq 443 10.0.0.0 0.0.0.255
 deny ip any any
!
interface GigabitEthernet0/0
 ip access-group OUTBOUND-WEB out
!
interface GigabitEthernet0/1
 ip access-group INBOUND-REPLIES in
```

Note the source port 443 in the inbound rule: it matches replies from the web server to the internal client. The wildcard mask `0.0.0.255` covers the whole `10.0.0.0/24` range. Verification: `show access-lists` shows counters; generate traffic from a lab client and confirm both counters increase.

> [!warning]+ Access-affecting rule set
>
> Applying ACLs to router interfaces carrying your management session can disconnect you. Keep console access, configure one interface at a time, and roll back with `no ip access-group <name> {in|out}` on the interface. Use `reload in 5` before committing on real hardware and `reload cancel` after verification.

## Implementation with iptables

An iptables rule without `-m conntrack` is stateless for that rule. The following opens only the request direction; replies would be dropped unless a second rule allows them.

```bash
# Purpose: demonstrate stateless iptables rules (Ubuntu 24.04)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -A FORWARD -s 10.0.0.0/24 -p tcp --dport 443 -j ACCEPT
sudo iptables -A FORWARD -d 10.0.0.0/24 -p tcp --sport 443 -j ACCEPT
sudo iptables -L FORWARD -n -v --line-numbers
```

The second rule permits packets whose source port is 443 back to the internal range. This is the stateless equivalent of the Cisco inbound rule. Compare with the stateful form from [[Stateful-Inspection]], where a single `ct state established` rule replaces it.

> [!warning]+ Access-affecting rule set
>
> Setting default policies to DROP before adding all needed rules can cut off remote access. Keep console access, snapshot the VM, and roll back with `sudo iptables -F` after saving the previous state with `iptables-save`.

## Implementation with nftables

Omitting `ct state` makes an nftables rule stateless:

```bash
# Purpose: stateless nftables forward rules (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 tcp dport 443 accept
sudo nft add rule inet filter forward ip daddr 10.0.0.0/24 tcp sport 443 accept
sudo nft list ruleset
```

Because there is no `ct state established,related accept`, replies are permitted only by the second rule. Test an outbound HTTPS connection and confirm both counters increase. Rollback with `sudo nft delete table inet filter`.

## Packet logic test

Given these rules, predict the action for each packet.

| Packet | Source | Destination | Action | Reason |
|---|---|---|---|---|
| 1 | `10.0.0.50:51234` | `203.0.113.10:443` | Allow | Rule 1 matches |
| 2 | `203.0.113.10:443` | `10.0.0.50:51234` | Allow | Rule 2 matches |
| 3 | `203.0.113.99:443` | `10.0.0.50:51234` | Allow | Rule 2 matches, even though no connection exists |
| 4 | `10.0.0.50:51234` | `203.0.113.10:80` | Drop | No rule matches; implicit deny |

Packet 3 is the security problem: the stateless rule allows it because it resembles a reply. A stateful firewall would drop it since no matching connection exists.

## Advantages and limitations

Advantages:

- No state table, so no memory exhaustion from connection floods.
- Deterministic behaviour; each packet's fate is easy to predict.
- Very fast and available on simple hardware.
- Useful for anti-spoofing rules at edges, such as denying packets from private addresses arriving on the internet interface.

Limitations:

- Larger rule sets to handle both directions.
- Spoofed replies can pass if rule patterns are broad.
- ICMP and multi-channel protocols such as FTP are awkward because they need extra rules.
- Fragmented packets can evade port checks because only the first fragment carries port numbers.

## Detection and mitigation

When stateless filters are used, strengthen them with:

- anti-spoofing ingress filters (RFC 2827 / BCP 38) denying source addresses that cannot be valid on an interface;
- narrow ephemeral port ranges where the operating system permits configuration;
- stateful devices at more important boundaries;
- logging of unexpected inbound packets to high ports;
- IDS rules that detect SYN-ACK floods or packets with suspicious source ports.

## Verification checklist

1. Write down the request and reply packet fields before configuring.
2. Confirm both directions are permitted by explicit rules.
3. Send a forged reply packet in the lab and observe that a stateless rule may allow it.
4. Compare with a stateful rule set and confirm the forged packet is dropped.
5. Check counters to confirm the expected rules matched.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, May 2000. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
