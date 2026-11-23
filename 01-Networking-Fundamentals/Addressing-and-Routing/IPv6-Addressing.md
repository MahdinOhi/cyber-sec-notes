---
title: IPv6 Addressing
aliases:
  - IPv6 Address Format
  - IPv6 Notation
  - IPv6 Address Configuration
tags:
  - networking
  - addressing
  - ipv6
  - configuration
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv6 Addressing

> [!info]+ Key idea
>
> An IPv6 address is 128 bits written as eight hexadecimal groups. A device can suppress leading zeros and compress one run of all-zero groups with a double colon, and it can build its own address from a router advertisement using SLAAC.

## Why IPv6 uses 128 bits

IPv6 was designed to solve IPv4 address exhaustion. An IPv6 address is 128 bits long, giving 2¹²⁸ possible addresses, roughly 3.4 × 10³⁸. That is enough to assign a large block to nearly every device, and it removes the need for most address sharing.

The addressing architecture is defined in RFC 4291, which obsoletes RFC 2373. You may still see RFC 2373 cited in older books; RFC 4291 is the current reference. The address types are described in [[IPv6-Address-Types]].

## Hexadecimal notation

Because 128 bits would be unreadable in binary, IPv6 uses hexadecimal (base 16). One hex digit represents 4 bits, so a 16-bit group is 4 hex digits and a byte is 2 hex digits. Hex digits are 0 through 9 and A through F, where A is 10 and F is 15. Case is not significant.

The preferred form is eight groups of up to four hex digits separated by colons:

```text
2001:0DB8:0000:0000:0008:0800:200C:417A
 |    |    |    |    |    |    |    |
  16 bits per group x 8 groups = 128 bits
```

Each group is called a hextet, meaning a hexadecimal 16-bit group.

## Rules for shortening addresses

There are three standard ways to write an IPv6 address more compactly.

1. Suppress leading zeros in any group. `0DB8` becomes `DB8`, and `0008` becomes `8`. Every group must still have at least one digit.
2. Replace one continuous run of all-zero groups with `::`. This is zero compression. The double colon can appear only once, because otherwise the number of omitted groups would be ambiguous.
3. In mixed IPv4 and IPv6 environments, the last 32 bits can be written in dotted decimal, as in `::ffff:192.0.2.128`.

### Worked compression examples

All of the following pairs are equivalent. They are taken from the examples in RFC 4291.

```text
Full:       2001:0DB8:0000:0000:0008:0800:200C:417A
Compressed: 2001:db8::8:800:200c:417a

Full:       FF01:0:0:0:0:0:0:101
Compressed: FF01::101

Full:       0:0:0:0:0:0:0:1
Compressed: ::1                         (loopback)

Full:       0:0:0:0:0:0:0:0
Compressed: ::                          (unspecified address)

Full:       0:0:0:0:0:0:13.1.68.3
Compressed: ::13.1.68.3                 (IPv4 in low 32 bits)

Full:       0:0:0:0:0:FFFF:129.144.52.38
Compressed: ::ffff:129.144.52.38        (IPv4-mapped address)
```

For the first example, the two zero groups in the middle are replaced by `::`, leaving eight total groups when expanded. For the loopback address, seven zero groups are replaced by `::` and the remaining group is `1`.

> [!warning]+ Two common notation errors
>
> You may drop leading zeros but not trailing zeros. `2001:db8:0:cd3` is invalid for a prefix whose group is `0CD3`, because the trailing zero was removed. Also, `::` may appear only once: an address such as `2001::db8::1` cannot be expanded unambiguously.

## Address structure: prefix and interface ID

An IPv6 unicast address has two broad parts:

```text
|      n bits       |        128 - n bits          |
+-------------------+------------------------------+
|  subnet prefix    |        interface ID          |
+-------------------+------------------------------+
```

The prefix identifies the network, and the interface ID identifies a device on that network. For global unicast addresses the two parts are normally split at 64 bits: a `/64` prefix followed by a 64-bit interface ID. RFC 4291 specifies that global unicast addresses not beginning with binary `000` use a 64-bit interface ID, so `/64` is the practical default for local networks.

A global unicast address can be divided more finely:

```text
| global routing prefix | subnet ID | interface ID |
```

The provider or registry assigns the global routing prefix. The organization uses the subnet ID to distinguish links inside its site, and the interface ID identifies the device on a link. [[CIDR-Notation]] explains why prefix lengths work this way.

## EUI-64 and interface identifiers

RFC 4291 allows an interface ID to be derived from a 48-bit MAC address using Modified EUI-64. The device inserts the hex value `FFFE` in the middle of the MAC and flips the universal/local bit in the first byte.

Worked example with MAC `00:1A:2B:3C:4D:5E`:

```text
MAC address:          00:1A:2B | 3C:4D:5E
Flip U/L bit:         02:1A:2B | 3C:4D:5E    (first byte 0x00 -> 0x02)
Insert FFFE:          02:1A:2B:FF:FE:3C:4D:5E
Interface ID:         021a:2bff:fe3c:4d5e
With prefix /64:      2001:db8:1:0:021a:2bff:fe3c:4d5e
Compressed:           2001:db8:1::21a:2bff:fe3c:4d5e
```

The first byte `00` is binary `00000000`. Its universal/local bit is the second least significant bit, with value `0x02`. Flipping it gives `00000010`, or `02`. The result still starts with the vendor's OUI apart from that one bit.

EUI-64 makes an address predictable from the hardware address, which is convenient but reduces privacy. Most modern systems therefore use randomized or randomly generated interface IDs instead, as described next.

## Privacy extensions

Because an EUI-64 interface ID stays the same wherever a device goes, it can be used to track that device across networks. Privacy extensions for SLAAC create temporary, randomly generated interface IDs that change over time. The original specification was RFC 4941, later obsoleted by RFC 8981.

A device normally keeps a stable address for incoming connections and uses temporary addresses for outgoing connections. DNS records can then point to the stable address while everyday browsing uses addresses that rotate. This is the IPv6 equivalent of the MAC randomization discussed in [[MAC-Addressing]].

## Scope IDs and link-local addresses

Every IPv6-enabled interface automatically has a link-local address in the `fe80::/10` range. Link-local addresses work only on one link and are never forwarded by routers. Because the same link-local address can exist on several interfaces of one device, an address may need a scope identifier (also called a zone index) to say which interface to use.

```bash
# Linux: ping a link-local address on a specific interface
ping fe80::1%eth0
```

```text
Windows: the scope ID is usually a numeric interface index
ping fe80::1%12
```

The `%eth0` suffix tells Linux to use interface `eth0`. Windows uses a number that you can find with `netsh interface ipv6 show interfaces`. Without a scope identifier, the operating system cannot decide which interface you mean. Link-local addressing is covered further in [[IPv6-Address-Types]].

## How IPv6 addresses are assigned

| Method | How it works | Typical use |
|---|---|---|
| SLAAC | Router Advertisement gives the prefix; the device picks its own interface ID | Ordinary client devices |
| DHCPv6 stateful | A server assigns addresses and other settings | Organizations needing central control |
| Static | An administrator configures the address manually | Servers, routers, lab devices |
| Link-local | The device creates an `fe80::` address automatically | Every IPv6 interface |

SLAAC is defined in RFC 4862. Before using a new address, the device performs Duplicate Address Detection (DAD) to check that no neighbour already uses it. A device can hold several IPv6 addresses at once: a link-local address, a stable global address, and one or more temporary addresses.

## Configuration commands

The examples use the documentation prefix `2001:db8::/32`, which is reserved by RFC 3849 and is safe to use in exercises.

### Linux

```bash
# Show all IPv6 addresses on an interface
ip -6 addr show dev eth0

# Add a static global unicast address
sudo ip -6 addr add 2001:db8:1::50/64 dev eth0

# Show IPv6 routes
ip -6 route show
```

The `-6` option restricts the command to IPv6. In `ip -6 addr add`, the `/64` is the prefix length, not a host count. Removing an address uses the same syntax with `del` instead of `add`. Changes made this way are not persistent across reboot unless saved in the distribution's network configuration.

### Windows

```text
ipconfig
ipconfig /all
netsh interface ipv6 show addresses
```

`ipconfig /all` shows IPv6 addresses, their scope, the default gateway, and DNS servers. The `netsh interface ipv6 show addresses` command lists IPv6 addresses per interface. PowerShell equivalents include `Get-NetIPAddress -AddressFamily IPv6`.

## Summary

IPv6 addresses are 128 bits written as eight hexadecimal groups. Leading zeros may be dropped and one run of zero groups may be replaced by `::`. An address normally has a `/64` prefix and a 64-bit interface ID, which can be derived from a MAC address using EUI-64 or generated randomly for privacy. Addresses come from SLAAC, DHCPv6, manual configuration, or automatic link-local assignment.

## References

- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — current definition of IPv6 text representation, address structure, EUI-64, and address types.
- [RFC 2373: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc2373) — the older specification superseded by RFC 4291, included for historical reference.
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862) — SLAAC and Duplicate Address Detection.
- [RFC 8981: Temporary Address Extensions for Stateless Address Autoconfiguration in IPv6](https://www.rfc-editor.org/rfc/rfc8981) — current privacy address specification; obsoletes RFC 4941.
- [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849) — defines the `2001:db8::/32` example prefix.
- [Linux manual page: ip-address(8)](https://man7.org/linux/man-pages/man8/ip-address.8.html) — syntax for `ip -6 addr show` and `ip -6 addr add`.
