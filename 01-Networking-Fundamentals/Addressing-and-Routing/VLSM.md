---
title: Variable Length Subnet Masking (VLSM)
aliases:
  - VLSM
  - Variable Length Subnetting
  - Unequal Subnets
tags:
  - networking
  - addressing
  - ipv4
  - subnetting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Variable Length Subnet Masking (VLSM)

> [!info]+ Key idea
>
> VLSM uses different prefix lengths inside one address block so each subnet is sized for the number of hosts it actually needs. The rule is to allocate the largest subnets first, starting each one on a boundary that matches its size.

## The problem with fixed-length subnetting

[[Subnetting-Fundamentals]] showed how to split `192.168.1.0/24` into equal pieces. If you choose `/27`, you get 8 subnets of 30 usable hosts each. That works well when every group has about 30 devices.

Real networks are rarely that tidy. Suppose one group needs 100 hosts, another needs 50, a third needs 25, and a router link needs 2. With fixed-length subnetting you must pick one size for everything:

- Choose `/27` with 30 usable hosts: only the 25-host and 2-host groups fit. The 50-host and 100-host groups do not fit at all.
- Choose `/25` with 126 usable hosts: all groups fit, but the 50-host group wastes 76 addresses, the 25-host group wastes 101, and the router link wastes 124.

The waste adds up quickly, especially with private address space that must be shared among many subnets. Variable Length Subnet Masking (VLSM) fixes this by allowing a different mask for each subnet.

VLSM was made practical by classless routing, which carries the prefix length with each route. RFC 1812 describes the router requirements that support it, and RFC 1878 publishes the subnet tables used for planning. Legacy classful protocols such as RIPv1 do not carry mask information and cannot support VLSM; see [[RIP]].

## The allocation procedure

```mermaid
flowchart TD
    A[List every required host count] --> B[Sort requirements from largest to smallest]
    B --> C[For the largest remaining group, find the smallest h where 2 to the power h minus 2 is at least the requirement]
    C --> D[Prefix = 32 minus h]
    D --> E[Place the subnet at the next free aligned boundary]
    E --> F[Record network, usable range, and broadcast]
    F --> G{More groups left?}
    G -->|Yes| C
    G -->|No| H[Verify no ranges overlap and none are wasted]
```

The loop in the middle is the heart of VLSM. Choosing the smallest sufficient h prevents waste, and starting at the next aligned boundary prevents overlaps. Doing the largest groups first matters: a 100-host subnet needs a wide `/25` boundary that a small 2-host subnet could accidentally occupy.

## Fully worked example: 172.16.0.0/16

Starting block: `172.16.0.0/16`, which contains 65,536 addresses. Requirements: 100 hosts, 50 hosts, 25 hosts, and 2 hosts.

### Step 1: Sort and choose host bit counts

For each requirement, find the smallest h such that 2ʰ − 2 is at least the requirement.

- 100 hosts: 2⁶ − 2 = 62 is too small; 2⁷ − 2 = 126 works. So h = 7 and the prefix is 32 − 7 = `/25`.
- 50 hosts: 2⁵ − 2 = 30 is too small; 2⁶ − 2 = 62 works. So h = 6 and the prefix is `/26`.
- 25 hosts: 2⁴ − 2 = 14 is too small; 2⁵ − 2 = 30 works. So h = 5 and the prefix is `/27`.
- 2 hosts: 2¹ − 2 = 0 and 2² − 2 = 2, so h = 2 and the prefix is `/30`.

### Step 2: Allocate from the largest to the smallest

1. The `/25` has a block size of 128, so it starts at `172.16.0.0`. It occupies `.0` through `.127`.
2. The next free address is `.128`. A `/26` has block size 64 and `.128` is a valid multiple of 64, so it fits exactly. It occupies `.128` through `.191`.
3. The next free address is `.192`. A `/27` has block size 32 and `.192` is a multiple of 32, so it fits. It occupies `.192` through `.223`.
4. The next free address is `.224`. A `/30` has block size 4 and `.224` is a multiple of 4. It occupies `.224` through `.227`.

### Step 3: Show the binary alignment

The last octet of each boundary, in binary, confirms that every subnet starts where it should:

```text
/25 mask last octet: 10000000  (128) -> boundaries at 00000000 and 10000000
/26 mask last octet: 11000000  (192) -> boundaries at 00000000, 01000000, 10000000, 11000000
/27 mask last octet: 11100000  (224) -> boundaries every 32 values
/30 mask last octet: 11111100  (252) -> boundaries every 4 values
```

Check the addresses we chose: 0 (`00000000`) is a valid `/25` start; 128 (`10000000`) is a valid `/26` start; 192 (`11000000`) is a valid `/27` start; 224 (`11100000`) is a valid `/30` start. Each one has zeros in all host bit positions.

Verify the 2-host subnet with bitwise AND. Host `172.16.0.225` has last octet `11100001`; the `/30` mask is `11111100`:

```text
  11100001
AND
  11111100
  --------
  11100000  = 224 -> network 172.16.0.224/30
```

Setting the two host bits to 1 gives `11100011` = 227, the broadcast address. The usable addresses are 225 and 226, exactly two. The method is the same one used in [[Subnet-Masks]] and [[Network-Address-and-Broadcast-Address]].

### Step 4: The finished table

| Requirement | Host bits h | Prefix | Mask | Network address | Usable host range | Broadcast address |
|---|---|---|---|---|---|---|
| 100 hosts | 7 | `/25` | `255.255.255.128` | `172.16.0.0/25` | `172.16.0.1` – `172.16.0.126` | `172.16.0.127` |
| 50 hosts | 6 | `/26` | `255.255.255.192` | `172.16.0.128/26` | `172.16.0.129` – `172.16.0.190` | `172.16.0.191` |
| 25 hosts | 5 | `/27` | `255.255.255.224` | `172.16.0.192/27` | `172.16.0.193` – `172.16.0.222` | `172.16.0.223` |
| 2 hosts | 2 | `/30` | `255.255.255.252` | `172.16.0.224/30` | `172.16.0.225` – `172.16.0.226` | `172.16.0.227` |

Check the overall arithmetic: the four blocks occupy 128 + 64 + 32 + 4 = 228 addresses, from `.0` through `.227`. Addresses `.228` through `.255` and all of `172.16.1.0` through `172.16.255.0` remain available for future growth.

> [!note+] A note on two-host links
>
> RFC 3021 defines a `/31` that provides two usable addresses for point-to-point links without a broadcast address. Some networks use that for router-to-router links. The `/30` above is the conventional textbook answer and works everywhere, so it is used here.

## Design rules for VLSM

1. Sort by size, largest first. Placing a large block after small ones often forces you to move the small ones.
2. Choose the smallest prefix that satisfies the host count. Use 2ʰ − 2, not 2ʰ, when deciding.
3. Align every subnet on a boundary equal to its block size. A `/26` must start at a multiple of 64, a `/27` at a multiple of 32, and so on.
4. Leave room for growth. If a group needs 100 hosts today and may need 180 tomorrow, consider a `/24` instead of a `/25`.
5. Keep a written plan. Record the prefix, network address, usable range, broadcast address, and purpose of every subnet. Overlapping subnets are a common source of routing failures.
6. Use classless routing protocols. RIPv2, [[OSPF]], EIGRP, and [[BGP]] carry prefix information; RIPv1 does not.
7. Keep summaries possible. Where you can, arrange subnets so a router can still aggregate them into a shorter route. [[CIDR-Notation]] explains how.

## Common mistakes

- Allocating the smallest subnet first, which can block a later large subnet from finding an aligned boundary.
- Using 2ʰ instead of 2ʰ − 2, which assigns the network or broadcast address to a host.
- Placing a `/26` at an address such as `.64` after a `/25` already used `.0` through `.127`. That is an overlap.
- Forgetting that alignment is relative to the-zero starting point of the whole block, not to whatever address you happened to stop at.
- Applying VLSM with a classful routing protocol, which will not carry the varying masks.

## Security connection

VLSM lets an addressing plan mirror the security plan. A small `/30` can isolate a router link, a `/26` can hold a tightly controlled server group, and a larger `/25` can hold general users. Firewalls and access control lists can then be written around precise ranges instead of broad class-sized blocks. Accurate documentation is essential: an overlapping or mis-sized subnet can route traffic around a control that the administrator believed was in place.

## Summary

VLSM assigns different prefix lengths to different subnets inside one block. Sort requirements from largest to smallest, choose the smallest h where 2ʰ − 2 meets the requirement, place each subnet at the next aligned boundary, and verify that no ranges overlap. The result is an addressing plan that fits real host counts instead of forcing every group into one size.

## References

- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812) — router requirements that enable variable-length subnetting and classless routing.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — reference subnet tables with host counts and broadcast addresses.
- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — the original subnetting standard that VLSM extends.
- [RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021) — the two-address exception used for router links.
- [RFC 4632: Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632) — prefix notation used in VLSM designs.
