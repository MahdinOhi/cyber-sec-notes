---
title: IPv4 Address Classes (Historical)
aliases:
  - Classful Addressing
  - Class A B C D E
  - Address Classes
tags:
  - networking
  - addressing
  - ipv4
  - history
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv4 Address Classes (Historical)

> [!info]+ Key idea
>
> Early IPv4 assigned addresses in fixed classes A through E, where the first few bits decided the network size. The system wasted large address blocks and inflated routing tables, so it was replaced by CIDR. Learn it to read old documentation, not to design modern networks.

> [!warning]+ Historical and deprecated practice
>
> Classful addressing is no longer how addresses are allocated or routed on the internet. Everything in this note describes a system superseded by Classless Inter-Domain Routing (CIDR) in 1993. Modern network design uses prefix lengths such as `/24` and `/26` as described in [[CIDR-Notation]].

## Where classes came from

RFC 791, published in 1981, defined the original IPv4 address format. At that time there was no separate prefix length written with an address. Instead, the network and host portions were implied by the first bits of the address itself. A router could look at the first one, two, or three bits and immediately know how many bits belonged to the network.

This was a reasonable simplification when the internet was a small research network. It removed the need to distribute a separate mask with every route. As the internet grew, the rigidity became a serious problem.

## The five classes

The leading bits of the first octet determine the class. The table below shows the full historical picture.

| Class | Leading bit pattern | First-octet decimal range | Default mask | Network bits | Networks available | Addresses per network | Usable hosts per network |
|---|---|---|---|---|---|---|---|
| A | `0` | 1–126 | `255.0.0.0` (`/8`) | 8 | 126 | 16,777,216 | 16,777,214 |
| B | `10` | 128–191 | `255.255.0.0` (`/16`) | 16 | 16,384 | 65,536 | 65,534 |
| C | `110` | 192–223 | `255.255.255.0` (`/24`) | 24 | 2,097,152 | 256 | 254 |
| D | `1110` | 224–239 | none | not split | not networks | multicast groups | not applicable |
| E | `11110` | 240–255 | none | not split | reserved | experimental use | not applicable |

Two first-octet values are missing from the usable ranges on purpose. The value 0 (`0.0.0.0/8`) historically meant "this network," and 127 (`127.0.0.0/8`) is reserved for loopback. That is why Class A has 126 usable network numbers rather than 128.

The network counts come directly from the remaining bits. For Class B, 2 leading bits are fixed as `10`, leaving 14 bits that can vary, so 2¹⁴ = 16,384 networks. For Class C, 3 leading bits are fixed, leaving 21 bits, so 2²¹ = 2,097,152 networks. Each host count uses the formula 2ʰ − 2, where h is the number of host bits; see [[Subnet-Masks]] for the derivation.

```mermaid
flowchart TD
    A[Read the first octet in binary] --> B{"First bit is 0?"}
    B -->|Yes| C[Class A: /8, 1-126]
    B -->|No| D{"First two bits are 10?"}
    D -->|Yes| E[Class B: /16, 128-191]
    D -->|No| F{"First three bits are 110?"}
    F -->|Yes| G[Class C: /24, 192-223]
    F -->|No| H{"First four bits are 1110?"}
    H -->|Yes| I[Class D: multicast, 224-239]
    H -->|No| J[Class E: reserved, 240-255]
```

The flowchart is a decision tree: you test the leading bits in order and stop at the first match. Notice that the ranges in the final boxes match the decimal ranges in the table.

## What Class D and Class E are used for

Class D addresses, `224.0.0.0` through `239.255.255.255`, are multicast addresses introduced by RFC 1112. A packet sent to a multicast address reaches a group of devices that have joined that group, rather than one device or every device. Routing protocols such as [[OSPF]] use multicast groups to exchange updates efficiently.

Class E addresses, `240.0.0.0` through `255.255.255.255`, were reserved for experimental use. With the exception of the limited broadcast address `255.255.255.255`, they are not assigned for ordinary use. Modern IANA records still list most of this space as reserved.

## The classful problem: wasted addresses

Classes allocate address blocks in only three sizes. Real organizations need many different sizes. That mismatch wastes addresses on a massive scale.

Consider a company that needs 300 host addresses.

- A Class C block provides 254 usable addresses, which is too few.
- The next choice is a Class B block, which provides 65,534 usable addresses.

The company uses 300 and leaves roughly 65,234 addresses unused. Those addresses cannot be given to another organization, because classful routing treats the entire Class B block as one unbreakable unit. Multiply this scenario by thousands of mid-sized organizations and you can see why the IPv4 supply ran out.

A single Class A block is even more extreme: 16,777,214 usable addresses in one unit. Holding one and using only a fraction of it is like renting an entire apartment building for one room.

## The second problem: routing table growth

Classful routing also affected the size of the global routing table. If an organization needed several networks, it obtained several registered network numbers. Every one of those networks had to appear as a separate entry in routers across the internet, even when all of them were reachable through the same provider.

By the early 1990s the internet's routing tables were growing faster than routers could handle, and the pool of unassigned Class B networks was nearly empty. Two changes addressed this:

- Subnetting, standardized in RFC 950, let an organization split one registered network into several smaller internal networks. The outside world still saw one route.
- Classless Inter-Domain Routing (CIDR), specified in RFC 1519 in 1993, removed the fixed class sizes entirely. Address blocks could be allocated in power-of-two sizes such as `/20` or `/23`, and several contiguous blocks could be combined into one routing entry. RFC 4632 later updated the CIDR specification.

Together these changes meant a company needing 300 addresses could receive a `/23` block (510 usable addresses) instead of a whole Class B, and a provider could represent many customers with a single aggregated route. [[CIDR-Notation]] shows the binary arithmetic behind that aggregation.

## Subnet zero and the all-ones subnet: a historical footnote

RFC 950 recommended that the all-zeros subnet number and the all-ones subnet number not be assigned to real subnets. In a network using 3 subnet bits, values `000` and `111` were therefore avoided, leaving 6 usable subnets instead of 8. The reason was a concern that an all-zeros value could be confused with the network itself, and an all-ones value with a broadcast.

RFC 1878, published in 1995, documents the modern practice clearly: all definable subnets, including subnet zero and the all-ones subnet, are usable. It explicitly calls the older exclusion obsolete. Modern operating systems and routing software follow this rule.

> [!tip]+ Recognizing old documentation
>
> If an old textbook says a `/26` split of a Class C network gives only 2 usable subnets of 62 hosts, it is applying the obsolete RFC 950 rule. The modern answer is 4 subnets of 62 hosts each, as shown in [[Subnetting-Fundamentals]]. Similarly, older Cisco IOS releases required the `ip subnet-zero` command to enable the first subnet; current systems use it by default.

Classful behavior also survives in some legacy routing protocols. Classful protocols such as RIPv1 do not include a subnet mask in their updates, so they assume the default class mask. Classless protocols such as RIPv2, [[OSPF]], and [[BGP]] carry prefix length information. See [[RIP]] and [[Dynamic-Routing]] for that side of the story.

## How to read classful addresses today

You may still see class terminology in three places:

- Old exam questions and archived documentation that predate 1993.
- Default masks mentioned as a convenience: a `/8` is still often called a "Class A-sized" block, and `/16` and `/24` are described the same way, even though classes no longer determine them.
- Historical discussions of the IPv4 address exhaustion problem.

When you see `10.0.0.0/8`, it is correct to say it has a Class A-sized default mask shape, but it is a private address range defined by RFC 1918, not an assigned Class A network. [[Public-and-Private-IP-Addresses]] explains that distinction.

## Summary

Classes were an early attempt to make address structure self-describing. Class A through C fixed the network size at 8, 16, or 24 bits; Class D was multicast; Class E was reserved. The fixed sizes wasted addresses and bloated routing tables, and CIDR replaced the system in 1993. Subnet zero and the all-ones subnet, once discouraged, are now fully usable.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — original address class definitions in Section 3.1.
- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — standardizes subnetting and contains the original recommendation against subnet zero.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — documents modern subnet tables and states that excluding all-zeros and all-ones subnets is obsolete.
- [RFC 1519: Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc1519) — the 1993 specification that replaced classful allocation.
- [RFC 4632: Classless Inter-Domain Routing (CIDR): an Address Assignment and Aggregation Strategy](https://www.rfc-editor.org/rfc/rfc4632) — the updated CIDR specification that obsoletes RFC 1519.
- [RFC 1112: Host Extensions for IP Multicasting](https://www.rfc-editor.org/rfc/rfc1112) — defines the Class D multicast range.
