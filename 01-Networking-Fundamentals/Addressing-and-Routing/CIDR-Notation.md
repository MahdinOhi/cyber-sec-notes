---
title: CIDR Notation
aliases:
  - Classless Inter-Domain Routing
  - Prefix Notation
  - Route Aggregation
tags:
  - networking
  - addressing
  - routing
  - subnetting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# CIDR Notation

> [!info]+ Key idea
>
> CIDR writes an address with a prefix length, such as `192.168.0.0/22`, and removes the fixed class sizes. It lets neighbouring blocks be combined into one shorter route, which saved IPv4 addresses and kept global routing tables from growing out of control.

## What CIDR changed

Classless Inter-Domain Routing (CIDR) was specified in RFC 1519 in 1993 and updated by RFC 4632. It replaced the classful system described in [[IPv4-Address-Classes]].

Before CIDR, the address class decided the mask: a network starting with `192` was assumed to be `/24` whether an organization needed 10 hosts or 200. Addresses were allocated in fixed blocks of 16,777,216, 65,536, or 256, with nothing in between.

CIDR introduced two ideas:

- The network portion can be any length from 0 to 32 bits, written explicitly as a prefix length.
- Multiple contiguous address blocks can be represented by one shorter prefix, a process called aggregation or supernetting.

Together these changes allowed an organization needing 300 addresses to receive a `/23` instead of an entire Class B block, and allowed a provider to advertise one route instead of hundreds.

## Prefix length notation

CIDR notation is `address/prefix-length`, where the prefix length is the number of leading 1 bits in the mask. The address part can be any address in the block, but by convention the network address is used.

| CIDR notation | Mask in binary (last octet shown) | Dotted decimal mask | Total addresses | Typical use |
|---|---|---|---|---|
| `10.0.0.0/8` | `11111111` | `255.0.0.0` | 16,777,216 | Large private network |
| `172.16.0.0/12` | `11110000` | `255.240.0.0` | 1,048,576 | RFC 1918 private block |
| `192.168.1.0/24` | `00000000` | `255.255.255.0` | 256 | Small local network |
| `192.168.1.64/26` | `11000000` | `255.255.255.192` | 64 | Subnet of a /24 |
| `192.168.1.64/27` | `11100000` | `255.255.255.224` | 32 | Smaller subnet |
| `203.0.113.5/32` | `11111111` | `255.255.255.255` | 1 | Single host route |

A `/32` is a route to exactly one address. It is common in host routes, firewall rules, and loopback interfaces of routers. A `/0` would mean all addresses and is used for the default route; see [[Default-Routes]].

If you need a refresher on converting a prefix to a dotted mask, [[Subnet-Masks]] shows the binary-to-decimal steps in detail.

## Aggregation: combining blocks

Aggregation works only when the blocks are contiguous and correctly aligned. The trick is to find how many leading bits the blocks have in common.

### Worked example: four /24 blocks into one /22

Suppose a provider has these four customer networks:

```text
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
```

The first two octets are identical, giving 16 common bits. Compare the third octet in binary:

```text
0 = 00000000
1 = 00000001
2 = 00000010
3 = 00000011
    ^^^^^^
    first 6 bits are the same in all four
```

The first 6 bits of the third octet are `000000` in every case. Only the last 2 bits vary. The common prefix is therefore 16 + 6 = 22 bits, and the four networks become:

```text
192.168.0.0/22
```

The `/22` mask is `255.255.252.0`, because the third octet `11111100` equals 252. The block size in the third octet is 256 − 252 = 4, which covers 0, 1, 2, and 3. The total address count is 2¹⁰ = 1,024, which is exactly 4 × 256. Every number is consistent.

### Worked example: the RFC 1918 172.16 block

The private range runs from `172.16.0.0` to `172.31.255.255`. The first octet is 172 for all addresses, giving 8 common bits. Compare the second octet:

```text
16 = 00010000
31 = 00011111
     ^^^^
     first 4 bits are 0001 in both
```

The common prefix is 8 + 4 = 12 bits, so the range is `172.16.0.0/12`. Its mask is `255.240.0.0`, and the second-octet block size is 256 − 240 = 16, covering values 16 through 31. This is why the range contains 16 `/16`-sized blocks, not one.

> [!important]+ Alignment matters
>
> Four `/24` networks combine into a `/22` only if they start at a multiple of 4 in the third octet. `192.168.1.0/24` through `192.168.4.0/24` cannot be aggregated into a single `/22`, because 1 is not a multiple of 4. Check alignment by confirming that every bit after the prefix is 0 in the first network address.

## Route summarization in the real world

Aggregation matters because every router on the internet must store a route to reach a destination. If a provider has 1,024 customers each with a `/24`, advertising all of them individually would create 1,024 routing table entries. With aggregation, the provider advertises one `/22` and hides the internal detail. The router still reaches every customer, because the more specific decision happens inside the provider's network.

This is the job of [[BGP]], the routing protocol between large networks. A router that receives both an aggregated route and a more specific route prefers the longer prefix, a rule called longest-prefix matching and explained in [[Routing-Tables]]. Aggregation shrinks tables; longest-prefix matching keeps routing accurate when exceptions exist.

Aggregation and subnetting are opposite directions of the same operation:

- Subnetting, described in [[Subnetting-Fundamentals]], divides one block into longer prefixes.
- Aggregation combines several longer prefixes into one shorter prefix.

## How CIDR fixed classful waste

Recall the classful problem from [[IPv4-Address-Classes]]: a company needing 300 hosts had to take a Class B block of 65,536 addresses because a Class C block held only 254. With CIDR, the same company can be assigned a `/23`, which holds 512 addresses with 510 usable hosts. The remaining addresses in that block can be assigned elsewhere.

CIDR also slowed routing table growth. Before 1993, each registered network number required its own entry. After CIDR, providers could aggregate many customer networks into one advertisement. Without this change, the global routing table would have grown far beyond the capacity of routers at the time.

The effect was not permanent: address exhaustion still arrived, which is why [[NAT]] and [[IPv6-Addressing]] exist. But CIDR extended the life of IPv4 by many years and remains the addressing model used today.

## Notation examples for everyday use

| What you want to express | Notation | Meaning |
|---|---|---|
| A whole private range | `10.0.0.0/8` | All addresses from 10.0.0.0 to 10.255.255.255 |
| A single local network | `192.168.1.0/24` | 256 addresses, 254 usable |
| A point-to-point router link | `10.0.0.0/30` | 4 addresses, 2 usable |
| One specific host in a rule | `203.0.113.5/32` | Exactly one address |
| A default route | `0.0.0.0/0` | All destinations, used when no specific route matches |
| An aggregated customer block | `192.168.0.0/22` | Four consecutive /24 networks |

## Common mistakes

- Writing the host count instead of the prefix. `/24` means 24 network bits, not 24 hosts. It leaves 8 host bits and 256 addresses.
- Assuming an address must end in `.0`. CIDR allows any address to be written with a prefix, but routes normally use the network address for clarity.
- Aggregating non-contiguous blocks. A gap of even one network breaks the shared prefix.
- Aggregating misaligned blocks. Check that the first address has zeros in all bits beyond the new prefix.
- Forgetting that CIDR applies to IPv6 too. IPv6 uses prefixes such as `2001:db8:1::/64` in exactly the same way.

## Summary

CIDR replaced fixed address classes with explicit prefix lengths. A prefix is the count of leading mask bits, and writing `address/prefix` replaces a dotted mask. Contiguous, aligned blocks can be combined into a shorter prefix, which saves addresses and keeps routing tables small. The same notation is used in IPv4, IPv6, routing tables, and firewall rules.

## References

- [RFC 1519: Classless Inter-Domain Routing (CIDR): an Address Assignment and Aggregation Strategy](https://www.rfc-editor.org/rfc/rfc1519) — the original CIDR specification from 1993.
- [RFC 4632: Classless Inter-Domain Routing (CIDR): an Address Assignment and Aggregation Strategy](https://www.rfc-editor.org/rfc/rfc4632) — updated CIDR specification that obsoletes RFC 1519.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — uses CIDR prefixes to define the private address blocks.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — mask, prefix, and address-count reference table.
- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271) — the protocol that carries aggregated routes between large networks.
