---
title: Subnetting Fundamentals
aliases:
  - Subnetting
  - Borrowing Host Bits
  - IPv4 Subnet Calculation
tags:
  - networking
  - addressing
  - ipv4
  - subnetting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Subnetting Fundamentals

> [!info]+ Key idea
>
> Subnetting means taking some host bits from an address block and using them as subnet bits. Borrowing one bit splits a block into two equal halves, borrowing two bits makes four, and each new subnet gets its own network address, broadcast address, and usable host range.

## Why subnetting exists

A single `/24` block can hold 254 devices on one logical network. That may work for a small office, but it creates problems as the network grows:

- Every broadcast sent by one device reaches every other device in the block. With hundreds of devices, broadcast traffic consumes a noticeable share of the bandwidth.
- One large network is hard to manage. A problem such as a rogue DHCP server or a loop affects every device in the block.
- Different groups have different security needs. Guests, employees, and servers should not all share one broadcast domain.
- Addresses are wasted when one flat block must span several physical locations connected by routers.

Subnetting solves this by dividing one registered block into smaller logical networks. Devices in different subnets communicate through a router, which limits broadcasts and gives you a natural place to apply firewall rules. The trade-off is that routers need more entries, which is why [[CIDR-Notation]] was invented to aggregate those entries.

> [!note+] Have the prerequisites ready
>
> This note assumes you can convert a decimal octet to 8-bit binary, as taught in [[IPv4-Addressing]], and that you understand how a mask works, as taught in [[Subnet-Masks]]. If a binary conversion below looks unfamiliar, go back to those notes first.

## The core mechanism: borrowing host bits

An address has 32 bits. A prefix length divides them into network bits and host bits. Subnetting moves the boundary to the right by taking bits from the host portion and calling them subnet bits.

For example, `192.168.1.0/24` has 24 network bits and 8 host bits. If you borrow 2 host bits, you get `/26`:

```text
Original /24:
11111111.11111111.11111111.00000000
                            \__ 8 host bits __/

Borrow 2 bits, new /26:
11111111.11111111.11111111.11000000
                            \11/ \__ 6 host bits __/
                             subnet bits
```

The original network portion plus the borrowed bits form the new prefix. Only the remaining host bits can be assigned to devices. Nothing about the physical cabling changes; this is a logical division.

## The three formulas

Three calculations cover almost every subnetting problem. Let b be the number of borrowed bits, and let h be the number of host bits remaining after borrowing.

```text
Number of subnets      = 2^b
Total addresses each   = 2^h
Usable host addresses  = 2^h - 2
```

The subtraction of 2 removes the network address (all host bits 0) and the broadcast address (all host bits 1). For the `192.168.1.0/24` example:

- Borrow 1 bit: /25, 2 subnets, 2⁷ = 128 addresses, 126 usable hosts.
- Borrow 2 bits: /26, 4 subnets, 2⁶ = 64 addresses, 62 usable hosts.
- Borrow 3 bits: /27, 8 subnets, 2⁵ = 32 addresses, 30 usable hosts.

A convenient shortcut for the size of each subnet in the last octet is:

```text
Block size = 256 - (decimal value of the mask's last octet)
```

For `/26` the last mask octet is 192, so the block size is 256 − 192 = 64. For `/27`, 256 − 224 = 32. This works because the mask octet is the sum of the place values of the 1 bits, and 255 is the sum of all eight place values. The remaining place values always total 255 minus the mask, and 256 rounds that up to the start of the next block.

## The subnetting procedure

```mermaid
flowchart TD
    A[Start with the original block and prefix] --> B[Write the original mask in binary]
    B --> C[Decide how many host bits to borrow]
    C --> D[New prefix = original prefix plus borrowed bits]
    D --> E[Build the new mask from ones then zeros]
    E --> F[Subnets = 2 to the power of borrowed bits]
    F --> G[Usable hosts = 2 to the power of remaining host bits minus 2]
    G --> H[Block size = 256 minus the last mask octet]
    H --> I[List network addresses by repeatedly adding the block size]
    I --> J[For each subnet, set host bits to 1 for the broadcast address]
    J --> K[Write the usable range between network and broadcast]
```

The diagram is a checklist. The first steps decide the shape of the subnets; the last steps fill in the actual numbers. Skipping the binary step and jumping straight to a shortcut is where most mistakes happen, because the shortcut does not tell you which bits changed.

## Fully worked example: 192.168.1.0/24 into /26

### Step 1: Understand the starting block

The block is `192.168.1.0/24`. Its mask is `255.255.255.0`, and the first three octets are fixed. Only the last octet can change, giving addresses from `192.168.1.0` through `192.168.1.255`, or 256 total addresses.

### Step 2: Borrow two bits

Moving from /24 to /26 borrows 2 bits. The new mask is:

```text
/26: 11111111 . 11111111 . 11111111 . 11000000
                                       128+64 = 192
New mask: 255.255.255.192
Remaining host bits: 6
```

### Step 3: Apply the formulas

```text
Subnets       = 2^2 = 4
Addresses each = 2^6 = 64
Usable hosts   = 64 - 2 = 62
Block size     = 256 - 192 = 64
```

The four network addresses must therefore be 0, 64, 128, and 192 in the last octet.

### Step 4: Show the binary for every subnet

The two leftmost bits of the last octet are the subnet bits. The six rightmost bits are host bits.

```text
Subnet 0: 00 000000 =   0   subnet, 00 111111 =  63   broadcast
Subnet 1: 01 000000 =  64   subnet, 01 111111 = 127   broadcast
Subnet 2: 10 000000 = 128   subnet, 10 111111 = 191   broadcast
Subnet 3: 11 000000 = 192   subnet, 11 111111 = 255   broadcast
```

Check the conversions: `01000000` is 64, `01111111` is 127, `10000000` is 128, `10111111` is 191, `11000000` is 192, and `11111111` is 255. Each broadcast address is exactly one less than the next network address, which is a useful consistency check.

### Step 5: Write the complete table

| Subnet | Network address | Network last octet in binary | Broadcast last octet in binary | Broadcast address | Usable host range | Usable hosts |
|---|---|---|---|---|---|---|
| 1 | `192.168.1.0/26` | `00 000000` | `00 111111` | `192.168.1.63` | `192.168.1.1` – `192.168.1.62` | 62 |
| 2 | `192.168.1.64/26` | `01 000000` | `01 111111` | `192.168.1.127` | `192.168.1.65` – `192.168.1.126` | 62 |
| 3 | `192.168.1.128/26` | `10 000000` | `10 111111` | `192.168.1.191` | `192.168.1.129` – `192.168.1.190` | 62 |
| 4 | `192.168.1.192/26` | `11 000000` | `11 111111` | `192.168.1.255` | `192.168.1.193` – `192.168.1.254` | 62 |

In each binary octet the first two bits are the borrowed subnet bits and the last six are host bits. Every address from `192.168.1.0` to `192.168.1.255` appears exactly once as either a network address, a usable host address, or a broadcast address.

### Step 6: Verify with a bitwise AND

Take host `192.168.1.130` and confirm which subnet it belongs to:

```text
Address: 11000000.10101000.00000001.10000010   (192.168.1.130)
Mask:    11111111.11111111.11111111.11000000   (255.255.255.192)
AND:     11000000.10101000.00000001.10000000   (192.168.1.128)
```

The result matches subnet 3 in the table. The broadcast address is found by setting all six host bits of the network address to 1:

```text
Network:   10000000
Broadcast: 10111111  = 191
```

So `192.168.1.130/26` is in the subnet whose usable range is `192.168.1.129` through `192.168.1.190`, with broadcast `192.168.1.191`. The full derivation of the broadcast calculation is in [[Network-Address-and-Broadcast-Address]].

## The same block divided into /27

Borrowing 3 bits instead gives 8 subnets of 30 usable hosts. The mask is `255.255.255.224`, because 224 = 128 + 64 + 32, and the block size is 256 − 224 = 32.

| Subnet | Network address | Broadcast address | Usable host range |
|---|---|---|---|
| 1 | `192.168.1.0/27` | `192.168.1.31` | `192.168.1.1` – `192.168.1.30` |
| 2 | `192.168.1.32/27` | `192.168.1.63` | `192.168.1.33` – `192.168.1.62` |
| 3 | `192.168.1.64/27` | `192.168.1.95` | `192.168.1.65` – `192.168.1.94` |
| 4 | `192.168.1.96/27` | `192.168.1.127` | `192.168.1.97` – `192.168.1.126` |
| 5 | `192.168.1.128/27` | `192.168.1.159` | `192.168.1.129` – `192.168.1.158` |
| 6 | `192.168.1.160/27` | `192.168.1.191` | `192.168.1.161` – `192.168.1.190` |
| 7 | `192.168.1.192/27` | `192.168.1.223` | `192.168.1.193` – `192.168.1.222` |
| 8 | `192.168.1.224/27` | `192.168.1.255` | `192.168.1.225` – `192.168.1.254` |

Notice that the broadcast address of one subnet is always one less than the network address of the next: 31 then 32, 63 then 64, and so on. If your table breaks that pattern, a calculation is wrong.

## Subnet sizes within a /24 at a glance

| Prefix | Borrowed bits | Mask last octet | Subnets | Usable hosts per subnet | Block size |
|---|---|---|---|---|---|
| /25 | 1 | 128 | 2 | 126 | 128 |
| /26 | 2 | 192 | 4 | 62 | 64 |
| /27 | 3 | 224 | 8 | 30 | 32 |
| /28 | 4 | 240 | 16 | 14 | 16 |
| /29 | 5 | 248 | 32 | 6 | 8 |
| /30 | 6 | 252 | 64 | 2 | 4 |

This pattern is the same no matter which `/24` you start with. The third octet changes only when you subnet a larger block such as a `/16`.

## Common mistakes

1. Forgetting to subtract 2. A `/26` has 64 total addresses but only 62 usable hosts. The first and last addresses in each subnet are reserved.
2. Treating the network address as usable. `192.168.1.0/26` is a network identifier, not a host. This rule comes from [[Network-Address-and-Broadcast-Address]].
3. Believing the first and last subnets are unusable. That was recommended in RFC 950 and is obsolete today; RFC 1878 documents modern practice. All four `/26` subnets above are valid.
4. Borrowing bits from the wrong side. You borrow from the rightmost host bits, not from the network bits. Borrowing from the left would change the larger network you were assigned.
5. ANDing decimal numbers. Bitwise AND works on binary digits. `130 AND 192` in decimal is meaningless; `10000010 AND 11000000` in binary gives `10000000`.
6. Confusing the broadcast address with the next network address. For `192.168.1.64/26` the broadcast is `.127`, not `.128`. The `.128` address starts the next subnet.
7. Using the wrong mask octet. A `/27` mask is `255.255.255.224`, not `255.255.255.223`. Mask octets are always sums of the binary place values 128, 64, 32, 16, 8, 4, 2, and 1.
8. Assuming every subnet must be the same size. Fixed-length subnetting wastes addresses when groups have different sizes. [[VLSM]] solves that problem.

## Practice problem

Split `192.168.10.0/24` into `/28` subnets. State the mask, number of subnets, usable hosts per subnet, and the subnet that contains `192.168.10.67`.

Answer: borrowing 4 bits gives 2⁴ = 16 subnets. The mask is `255.255.255.240`, the block size is 256 − 240 = 16, and there are 2⁴ − 2 = 14 usable hosts per subnet. The subnets start at 0, 16, 32, 48, 64, and so on up to 240. Host `192.168.10.67` falls in the block beginning at 64, so its network address is `192.168.10.64/28`, its broadcast address is `192.168.10.79`, and its usable range is `192.168.10.65` through `192.168.10.78`.

## Security connection

Subnet boundaries are security boundaries. A router or firewall between subnets can filter traffic that would be invisible on a single flat network. Splitting guest Wi-Fi from corporate systems, or servers from user workstations, limits how far an attacker can move after compromising one device. VLANs provide a related separation at the switch layer; see [[Switch]] and the Network Security domain. Subnetting also defines the scope of a penetration test, because the agreed address ranges describe what may and may not be tested.

## Summary

Subnetting borrows host bits to create multiple smaller networks from one block. Borrow b bits to get 2ᵇ subnets, keep h host bits to get 2ʰ − 2 usable addresses, and use 256 minus the last mask octet as the block size. Always write the binary, build the full table, and check that each broadcast address is one less than the next network address.

## References

- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — the original definition of subnet bits and the address mask.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — authoritative subnet tables, including the /24 examples and confirmation that all subnets are usable.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements for subnet masks, broadcast, and local versus remote delivery.
- [RFC 4632: Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632) — the modern prefix-length notation used throughout this note.
