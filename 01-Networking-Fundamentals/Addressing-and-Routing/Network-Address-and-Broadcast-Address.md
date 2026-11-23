---
title: Network Address and Broadcast Address
aliases:
  - Network ID and Broadcast ID
  - Reserved IPv4 Addresses
  - Directed vs Limited Broadcast
tags:
  - networking
  - addressing
  - ipv4
  - subnetting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Address and Broadcast Address

> [!info]+ Key idea
>
> In every IPv4 subnet the first address, with all host bits set to 0, is the network address, and the last address, with all host bits set to 1, is the broadcast address. Neither can be assigned to a normal host, so a subnet with 2ⁿ addresses has 2ⁿ − 2 usable host addresses.

## Two reserved addresses in every subnet

A subnet is a contiguous range of addresses. The mask divides each address into network bits and host bits. Two patterns in the host bits have special meaning:

- All host bits 0: the network address. It names the subnet itself and is used in routing tables.
- All host bits 1: the broadcast address. A packet sent there is intended for every device on that subnet.

Every other combination identifies an individual interface. This is why the usable range always starts one address after the network address and ends one address before the broadcast address.

For `192.168.1.0/24` the numbers are:

| Purpose | Address |
|---|---|
| Network address | `192.168.1.0` |
| First usable host | `192.168.1.1` |
| Last usable host | `192.168.1.254` |
| Broadcast address | `192.168.1.255` |
| Usable host count | 254 |

For a tiny `/30` subnet the same rule leaves only two usable addresses, which is why router-to-router links often use a `/30`.

## Calculating the network address with bitwise AND

The network address is found by ANDing the address with the mask, exactly as described in [[Subnet-Masks]]. Every host bit is cleared because the corresponding mask bit is 0.

### Worked example: 10.25.7.93/20

The `/20` mask is `255.255.240.0`. Only the third octet is interesting, because the first two mask octets are 255 and the last is 0.

```text
Address: 00001010 . 00011001 . 00000111 . 01011101   (10.25.7.93)
Mask:    11111111 . 11111111 . 11110000 . 00000000   (255.255.240.0)
AND:     00001010 . 00011001 . 00000000 . 00000000
Result:          10        .        25 .         0 .         0
```

The third octet is `00000111 AND 11110000 = 00000000`, so the network address is `10.25.0.0/20`.

The block size in the third octet is 256 − 240 = 16. The network addresses in this part of the `10.0.0.0/8` space are therefore `10.25.0.0`, `10.25.16.0`, `10.25.32.0`, and so on. Host `10.25.7.93` clearly falls in the first block.

## Calculating the broadcast address

There are three equivalent ways to get the broadcast address. All three must give the same answer, so you can use one as a check on another.

1. Set all host bits to 1 while keeping the network bits. This is the direct method.
2. OR the address with the inverted mask, also called the wildcard mask. For a `/20` the wildcard is `0.0.15.255`.
3. Add the block size minus 1 to the network address. For `10.25.0.0/20`, 0 + 16 − 1 = 15, so the broadcast is `10.25.15.255`.

The bitwise OR operation produces 1 if either input bit is 1:

| Bit A | Bit B | A OR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Applying method 1 to the example:

```text
Network:   00001010 . 00011001 . 00000000 . 00000000
Host bits:                       ^^^^       ^^^^^^^^   (12 bits for /20)
Broadcast: 00001010 . 00011001 . 00001111 . 11111111
Result:             10 .        25 .        15 .       255
```

The broadcast address is `10.25.15.255`. Method 3 gives the same result, and method 2 gives the same result because `7 OR 15 = 15` in the third octet and `93 OR 255 = 255` in the fourth.

### Second worked example: 172.16.5.200/12

The `/12` mask is `255.240.0.0`, leaving 20 host bits. ANDing gives the network address:

```text
Address: 10101100 . 00010000 . 00000101 . 11001000
Mask:    11111111 . 11110000 . 00000000 . 00000000
AND:     10101100 . 00010000 . 00000000 . 00000000
Network: 172.16.0.0
```

Setting the 20 host bits to 1 gives:

```text
10101100 . 00011111 . 11111111 . 11111111
       172 .        31 .       255 .       255
```

The broadcast address is `172.31.255.255`, confirming the full RFC 1918 range from [[Public-and-Private-IP-Addresses]].

```mermaid
flowchart TD
    A[Take the address and prefix length] --> B[AND address with mask to get the network address]
    B --> C[Count the host bits from the prefix]
    C --> D[Set those host bits to 1 in the network address]
    D --> E[The result is the directed broadcast address]
    B --> F[Add 1 to the network address for the first usable host]
    D --> G[Subtract 1 from the broadcast for the last usable host]
```

The diagram shows that both ends of the usable range fall out of the same two calculations. Compute the network and broadcast first, then fill in the middle.

## Directed versus limited broadcast

IPv4 has two important forms of broadcast.

A directed broadcast is addressed to a specific network. For the `192.168.1.0/24` subnet it is `192.168.1.255`. Routers can, in principle, forward a directed broadcast to the target network, where it is delivered to all hosts on that link. RFC 919 describes the original broadcast behavior.

A limited broadcast is `255.255.255.255`. It means "all devices on this local link" and is never forwarded by a router, no matter what the addressing plan looks like. DHCP Discover messages use the limited broadcast because a client does not yet know its address or network.

> [!important]+ Directed broadcasts are usually disabled
>
> Historically, forwarding directed broadcasts enabled the Smurf attack, in which an attacker spoofed a victim's source address and sent broadcasts that caused many hosts to reply at once. RFC 2644 changed the default so routers no longer forward directed broadcasts. Modern networks generally block them at borders.

Multicast is a different concept: it reaches only devices that joined a group. See [[Unicast-Broadcast-Multicast-and-Anycast]] and [[IPv6-Address-Types]].

## The history of subnet-router zero

Early IPv4 documents gave the all-zero host field a second meaning. RFC 950 discusses interpreting address zero as "this" network, and some systems treated an address whose host bits were all zero as referring to the network itself or to a router on that network. This usage is sometimes called subnet-router zero. RFC 1122 later recommended against assigning the all-zero or all-one host values to real hosts because of the ambiguity.

Modern practice is unambiguous: the all-zero host value is the network address, and it is never assigned to an interface. The all-one host value is the broadcast address, also never assigned. RFC 1878's subnet tables count them as reserved in every subnet. You may still see the old terminology in archived documentation, but it has no place in a modern addressing plan.

This is separate from the older rule about subnet zero (the all-zero subnet number) discussed in [[IPv4-Address-Classes]]. One rule concerns the host portion of an address; the other concerns the borrowed subnet portion.

## A useful consistency check

After building a subnet table, verify these four relationships:

1. First usable host = network address + 1.
2. Broadcast address = network address + block size − 1.
3. Last usable host = broadcast address − 1.
4. The next subnet's network address = previous broadcast address + 1.

If any check fails, the mask, block size, or binary conversion is wrong. These checks were used throughout [[Subnetting-Fundamentals]] and [[VLSM]].

## Security connection

Broadcast addresses appear in logs and captures for several reasons. Unexpected traffic to a directed broadcast may be a reconnaissance attempt or a reflection attack. A host that answers ARP requests for the broadcast address may be misconfigured. Network scanners often ping both the broadcast address and the network address while mapping a subnet, so seeing them in an intrusion detection alert is not automatically malicious. Understanding which addresses are reserved helps you interpret these events instead of treating every unusual destination as an attack.

## Summary

The network address has all host bits set to 0; the broadcast address has all host bits set to 1. Find the first with a bitwise AND against the mask and the second by setting the host bits to 1. Both are reserved, leaving 2ʰ − 2 usable hosts. A directed broadcast targets a specific subnet and is normally blocked by routers, while `255.255.255.255` is confined to the local link.

## References

- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — original discussion of all-zero and all-one address values in subnetted networks.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements on reserved host values and broadcast addresses.
- [RFC 1878: Variable Length Subnet Table For IPv4](https://www.rfc-editor.org/rfc/rfc1878) — subnet tables listing network, host range, and broadcast addresses.
- [RFC 919: Broadcasting Internet Datagrams](https://www.rfc-editor.org/rfc/rfc919) — defines broadcast addressing for IPv4 networks.
- [RFC 2644: Changing the Default for Directed Broadcasts in Routers](https://www.rfc-editor.org/rfc/rfc2644) — explains why directed broadcasts are disabled by default.
