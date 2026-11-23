---
title: Subnet Masks
aliases:
  - Subnet Mask
  - Prefix Length
  - Bitwise AND and Network Address
tags:
  - networking
  - addressing
  - ipv4
  - subnetting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Subnet Masks

> [!info]+ Key idea
>
> A subnet mask is a 32-bit pattern of consecutive 1s followed by consecutive 0s. It marks which bits of an IP address are the network portion and which are the host portion. A bitwise AND between an address and its mask gives the network address.

## Why a mask is needed

An IPv4 address alone does not tell you where the network boundary is. The address `192.168.1.10` could be part of a `/24` network that holds 254 hosts, or a `/26` network that holds 62 hosts. Both interpretations use exactly the same 32 bits. The device needs extra information to know which interpretation applies.

That extra information is the subnet mask. It is a second 32-bit number, written alongside the address, whose 1 bits cover the network portion and whose 0 bits cover the host portion. Subnetting was standardized in RFC 950, and subnet masks remain the mechanism IPv4 uses today even though classful addressing is gone.

## Contiguous 1s and 0s

A valid IPv4 subnet mask has all its 1 bits on the left and all its 0 bits on the right:

```text
/24 mask in binary:
11111111.11111111.11111111.00000000
\_______ 24 ones _______/ \__ 8 zeros __/

/26 mask in binary:
11111111.11111111.11111111.11000000
\______ 26 ones _______/ \__ 6 zeros __/
```

A 1 bit means "this bit belongs to the network." A 0 bit means "this bit belongs to the host." Because the boundary can be placed at bit 0 through bit 32, the mask always has one of 33 possible lengths.

Masks with alternating or scattered bits, such as `11111111.11111111.00011111.11000000`, are not valid modern subnet masks. RFC 950 mentioned non-contiguous masks as a theoretical option, but current equipment and routing protocols assume contiguous ones.

> [!warning]+ A mask is not an address
>
> `255.255.255.0` looks like an address because it is written the same way, but it is only a pattern of bits. It can never be assigned to a device.

## Two ways to write a mask

There are two common notations, and you should be fluent in both.

Dotted decimal notation writes the four octets in decimal. A `/24` mask is `255.255.255.0`. A `/26` mask is `255.255.255.192`.

Prefix length notation, also called CIDR notation, writes a slash followed by the number of leading 1 bits: `/24`, `/26`, `/12`. This form is shorter and is what modern routing tables and configuration tools use. [[CIDR-Notation]] explains why it replaced class-based thinking.

The conversion between them is pure arithmetic. To build a `/26` mask, write 26 ones and 6 zeros, split into octets, then convert each octet:

```text
26 ones then 6 zeros:
11111111 . 11111111 . 11111111 . 11000000
   255    .   255    .   255    . 128+64 = 192
Result: 255.255.255.192
```

Going the other way, `255.255.255.240` is `11111111.11111111.11111111.11110000`, which has 8 + 8 + 8 + 4 = 28 ones, so it is `/28`.

## Default masks

Before subnetting was common, the mask was implied by the address class. These are still useful reference points:

- Class A default: `/8` or `255.0.0.0`
- Class B default: `/16` or `255.255.0.0`
- Class C default: `/24` or `255.255.255.0`

[[IPv4-Address-Classes]] explains why these defaults existed and why they are now historical. A subnetted network uses a longer prefix than its default, which is why `192.168.1.0/26` is described as a subnet of the `192.168.1.0/24` block.

## How bitwise AND produces the network address

The bitwise AND operation compares two bits at the same position and produces 1 only when both bits are 1:

| Bit A | Bit B | A AND B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

When you AND an address with its mask, every host bit is multiplied by a mask bit of 0, so it becomes 0. Every network bit is multiplied by a mask bit of 1, so it is preserved unchanged. The result is the network address, also called the network ID or subnet ID.

```mermaid
flowchart TD
    A[Write the IP address in binary] --> C[Align the mask in binary beneath it]
    B[Write the mask in binary] --> C
    C --> D[Apply bitwise AND to each bit pair]
    D --> E[Convert the result back to dotted decimal]
    E --> F[Network address]
```

The two inputs in this diagram are independent, but both must be in binary before the AND step. Skipping the conversion and trying to AND decimal numbers directly is a common mistake.

### Worked example 1: 192.168.1.130/26

The mask for `/26` is `255.255.255.192`. First convert the address and mask to binary.

```text
Address 192.168.1.130:
11000000 . 10101000 . 00000001 . 10000010

Mask 255.255.255.192:
11111111 . 11111111 . 11111111 . 11000000
```

Now AND each column:

```text
  11000000 . 10101000 . 00000001 . 10000010
AND
  11111111 . 11111111 . 11111111 . 11000000
  --------------------------------------------
  11000000 . 10101000 . 00000001 . 10000000
```

The last octet is `10000010 AND 11000000 = 10000000`, which is 128 in decimal. The other three octets are unchanged because their mask bits are all 1. The network address is therefore `192.168.1.128`.

### Worked example 2: 172.16.5.200/12

The mask for `/12` is `255.240.0.0`.

```text
Address 172.16.5.200:
10101100 . 00010000 . 00000101 . 11001000

Mask 255.240.0.0:
11111111 . 11110000 . 00000000 . 00000000
AND
--------------------------------------------
10101100 . 00010000 . 00000000 . 00000000
```

The second octet is `00010000 AND 11110000 = 00010000`, which is 16. The third and fourth octets become 0 because every mask bit there is 0. The network address is `172.16.0.0`. This confirms that host `172.16.5.200` belongs inside the RFC 1918 private range described in [[Public-and-Private-IP-Addresses]].

### Worked example 3: 10.20.30.40/8

With only 8 network bits, the mask is `255.0.0.0`. ANDing leaves only the first octet, so the network address is `10.0.0.0`. This is why a `/8` block is often called a "Class A-sized" block even though classes are historical.

## The host count formula

If h bits remain for hosts, the number of distinct bit patterns is 2ʰ. Two of those patterns are reserved in a normal subnet:

- All host bits 0 is the network address.
- All host bits 1 is the broadcast address.

So the number of usable host addresses is:

```text
Usable hosts = 2^h - 2
```

For a `/26`, h = 32 − 26 = 6, so 2⁶ = 64 total addresses and 64 − 2 = 62 usable hosts. For a `/30`, h = 2, so 2² = 4 total addresses and 2 usable hosts, which is a common size for a point-to-point link between two routers.

> [!note]+ Exceptions for very small blocks
>
> A `/32` is a single host address with no subnetting. A `/31` has two addresses and is defined by RFC 3021 for point-to-point links, where both addresses are usable and no broadcast is needed. The 2ʰ − 2 rule applies to ordinary `/1` through `/30` subnets.

## Common mask reference table

This table covers /8 through /30. The same arithmetic extends in either direction.

| Prefix | Dotted decimal mask | Host bits | Total addresses | Usable hosts |
|---|---|---|---|---|
| /8 | 255.0.0.0 | 24 | 16,777,216 | 16,777,214 |
| /9 | 255.128.0.0 | 23 | 8,388,608 | 8,388,606 |
| /10 | 255.192.0.0 | 22 | 4,194,304 | 4,194,302 |
| /11 | 255.224.0.0 | 21 | 2,097,152 | 2,097,150 |
| /12 | 255.240.0.0 | 20 | 1,048,576 | 1,048,574 |
| /13 | 255.248.0.0 | 19 | 524,288 | 524,286 |
| /14 | 255.252.0.0 | 18 | 262,144 | 262,142 |
| /15 | 255.254.0.0 | 17 | 131,072 | 131,070 |
| /16 | 255.255.0.0 | 16 | 65,536 | 65,534 |
| /17 | 255.255.128.0 | 15 | 32,768 | 32,766 |
| /18 | 255.255.192.0 | 14 | 16,384 | 16,382 |
| /19 | 255.255.224.0 | 13 | 8,192 | 8,190 |
| /20 | 255.255.240.0 | 12 | 4,096 | 4,094 |
| /21 | 255.255.248.0 | 11 | 2,048 | 2,046 |
| /22 | 255.255.252.0 | 10 | 1,024 | 1,022 |
| /23 | 255.255.254.0 | 9 | 512 | 510 |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

Notice the pattern in the last octet for masks longer than /24. The mask values 128, 192, 224, 240, 248, and 252 correspond to binary `10000000`, `11000000`, `11100000`, `11110000`, `11111000`, and `11111100`. The block size is 256 minus the mask's last octet, so `/27` gives 256 − 224 = 32 addresses. That shortcut is derived properly in [[Subnetting-Fundamentals]].

## Where masks appear in practice

Masks are configured on every IPv4 interface, appear in routing tables, and are carried in DHCP replies. When you look at a route such as `192.168.1.0/24 via 192.168.1.1`, the mask is encoded in the `/24`. Operating systems also need the mask to decide whether a destination is local or remote, which is the first step described in [[Default-Gateway]].

Getting a mask wrong has immediate consequences. A mask that is too long makes a host think neighbors are remote, so it sends traffic to the router unnecessarily. A mask that is too short makes a host think remote devices are local, so it ARPs for an address that is not on the link and communication fails.

## Summary

A subnet mask is a contiguous run of 1s followed by 0s. Dotted decimal and prefix length are two ways to write the same pattern. ANDing the address with the mask yields the network address. The number of usable hosts is 2ʰ − 2, where h is the number of 0 bits. These operations are the building blocks of [[Subnetting-Fundamentals]].

## References

- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — first standard definition of the address mask and its use with bitwise AND.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — original address structure and the concept of network and host fields.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — reference table of masks, CIDR prefixes, address counts, and host ranges.
- [RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021) — the /31 exception to the usual host count rule.
- [RFC 4632: Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632) — modern prefix-length notation and address aggregation.
