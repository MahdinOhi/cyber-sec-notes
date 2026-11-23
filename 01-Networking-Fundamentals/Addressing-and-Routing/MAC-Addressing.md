---
title: MAC Addressing
aliases:
  - MAC Address
  - Hardware Address
  - Physical Address
tags:
  - networking
  - addressing
  - layer-2
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# MAC Addressing

> [!info]+ Key idea
>
> A MAC address is a 48-bit identifier used to deliver frames across one physical link. The first three bytes identify the hardware manufacturer and the last three identify the specific interface. Switches learn which port each MAC address is on by watching source addresses.

## What a MAC address is

MAC stands for Media Access Control. The address is a 48-bit number, which is 6 bytes, assigned to a network interface controller. It operates at the data link layer (Layer 2), below IP, and is used by Ethernet and Wi-Fi to deliver frames from one device to another on the same local network.

MAC addresses are written as hexadecimal numbers, a base-16 notation where each digit represents 4 bits. Bytes are separated by colons in Linux and most documentation, by hyphens in Windows, and by dots in Cisco style:

```text
Colon form:   00:1A:2B:3C:4D:5E
Windows form: 00-1A-2B-3C-4D-5E
Cisco form:    001A.2B3C.4D5E
```

All three describe the same address. Hexadecimal is used because one byte is exactly two hex digits, which is compact and easy to convert to binary.

## Structure of a 48-bit MAC address

```text
+-----------+-----------+----------------+
| Byte 1-3  | Byte 4-6  |                |
| OUI / MA-L| Device ID |                |
+-----------+-----------+----------------+
   24 bits      24 bits       48 total
```

- The first three bytes are the Organizationally Unique Identifier (OUI), now called MA-L (MAC Address Block Large) by the IEEE. The IEEE Registration Authority assigns a block to a manufacturer, who then assigns the remaining 24 bits to individual interfaces. Looking up `00:1A:2B` in the IEEE registry tells you which organization received that block.
- The last three bytes are chosen by the manufacturer and should be unique within that block.

This structure means a MAC address can hint at a vendor, but it does not prove it. Software can change the address, so vendor identification from a MAC is only a clue, not evidence of identity.

## The two flag bits in the first byte

The first byte of a MAC address carries two important flags. These are defined by IEEE 802 and are also discussed in RFC 7042.

| Flag | Bit position in first byte | Value 0 | Value 1 |
|---|---|---|---|
| Individual/Group (I/G) | Least significant bit | Unicast: one device | Multicast: a group |
| Universal/Local (U/L) | Second least significant bit | Globally unique, assigned by IEEE | Locally administered, set by software or an organization |

Consider the first byte `00`, binary `00000000`. Both flags are 0, so this is a globally unique unicast address. The first byte `01`, binary `00000001`, has the I/G bit set, so it is a multicast address. The first byte `02`, binary `00000010`, has the U/L bit set, so it is a locally administered unicast address.

> [!important]+ Bit order can be confusing
>
> IEEE 802 transmits the least significant bit of each byte first on the wire, which is the opposite of how IPv4 addresses are usually drawn in textbooks. That is why the flags are described as the last two bits of the first byte when the byte is written in normal hex notation. You do not need to do bit-level manipulation in normal network work; just remember that odd first-byte values ending in 1, 3, 5, and so on indicate multicast.

### Broadcast and multicast

The broadcast address is `FF:FF:FF:FF:FF:FF`, all 48 bits set to 1. A frame sent to this destination is delivered to every device on the local network segment. ARP requests and DHCP Discover messages use it.

A multicast address has the I/G bit set but is not the all-ones broadcast. IPv4 multicast frames use addresses beginning with `01:00:5E`, and IPv6 multicast frames begin with `33:33`. Network switches can forward multicast frames only to ports with interested devices when multicast snooping is enabled.

## How switches learn MAC addresses

A switch is a Layer 2 device that connects devices on the same network. It builds a MAC address table, sometimes called a content-addressable memory (CAM) table, that maps each learned MAC address to a physical port.

```mermaid
flowchart TD
    A[Frame arrives on port 1] --> B[Read the source MAC address]
    B --> C[Record source MAC as reachable on port 1]
    C --> D{Is the destination MAC in the table?}
    D -->|Yes| E[Forward the frame only out the known port]
    D -->|No| F[Flood the frame out all other ports in the VLAN]
    F --> G[The real destination replies, revealing its port]
```

The switch learns from source addresses, not destination addresses. Unknown unicast destinations are flooded, and broadcast destinations are always flooded. Entries have a finite lifetime and are removed when they age out, so a device moving to a different port is eventually relearned. The full device behavior is covered in [[Switch]].

This learning process has a security consequence: a device can inject frames with false source MAC addresses to poison the switch's table. That is the basis of MAC flooding attacks described below.

## Burned-in, temporary, and randomized addresses

The burned-in address (BIA) is the address written into the network card by the manufacturer. Historically it was stored in a permanent read-only memory. Modern devices usually store it in rewritable memory, and operating systems allow the effective address to be changed in software.

Several things can make the address you see different from the burned-in one:

- Virtual machines and containers are assigned synthetic addresses, often locally administered.
- Cloud providers assign addresses to virtual network interfaces dynamically.
- Bonding and teaming may present a shared address for several physical cards.
- Operating systems use temporary randomized addresses to protect privacy.

MAC randomization is common in Wi-Fi. A device may use a random locally administered address while scanning for networks so that access points and trackers cannot follow it using a stable hardware identifier. Many systems also use a different randomized address per network while still presenting a stable one to a trusted network.

> [!tip]+ Practical consequence
>
> A DHCP reservation or a MAC-based access control rule may stop working when a device randomizes its address. Keep that in mind when troubleshooting "the reservation suddenly stopped matching." The addressing side of DHCP reservations is explained in [[Static-and-Dynamic-IP-Addressing]].

## Security implications

MAC addresses are widely used in security controls, but they are weak identifiers.

- MAC spoofing: software can change a MAC address to impersonate another device, bypass a MAC allow-list, or hide its real hardware identity. An attacker can also copy the address of the default gateway to support an ARP spoofing attack.
- MAC flooding: an attacker sends many frames with random source MAC addresses to fill the switch's MAC table. When the table is full, the switch floods unknown destinations out every port, allowing the attacker to observe traffic that should have been isolated. This is often called a CAM table overflow attack.
- VLAN hopping and spoofed identities: forged addresses can be combined with other Layer 2 tricks to reach traffic belonging to other groups. See [[Switch]] for the switching side of these attacks.
- Tracking: a stable MAC address lets networks and observers correlate a device across locations and time. Randomization is a privacy defense against this.

Common defenses include port security on switches, which limits which MAC addresses and how many may appear on a port; IEEE 802.1X, which authenticates a device before granting network access; DHCP snooping and Dynamic ARP Inspection, which validate IP-to-MAC bindings; and encryption such as HTTPS, SSH, and VPNs, which protects data even when Layer 2 is untrusted.

> [!warning]+ Authorized use only
>
> Experiment with MAC changes, spoofing, and flooding only in an isolated lab with equipment you own. Do not use these techniques on a network you do not administer.

```bash
# Linux: show the current link-layer address
ip link show dev eth0

# Linux: view the neighbour table that maps IPs to MACs
ip neigh show
```

The `ip link show` output contains a `link/ether` line with the MAC address. `ip neigh show` displays the resolved IPv4-to-MAC mappings, which are produced by the process described in [[ARP-and-MAC-Resolution]].

## Summary

A MAC address is 48 bits: a 24-bit IEEE-assigned OUI followed by 24 vendor-assigned bits. The first byte's I/G bit distinguishes unicast from multicast, and the U/L bit distinguishes globally unique from locally administered. Broadcast uses all ones. Switches learn source MAC addresses per port and flood unknown destinations. Because addresses can be changed in software, MAC-based security controls must be backed by stronger mechanisms.

## References

- [RFC 7042: IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc7042) — discusses MAC address formats and the individual/group and universal/local bits.
- [IEEE SA: MAC Address Block Large (MA-L)](https://standards.ieee.org/products-programs/regauth/oui/) — official registration information; MA-L was formerly called OUI.
- [IANA: IEEE 802 Numbers](https://www.iana.org/assignments/ieee-802-numbers/ieee-802-numbers.xhtml) — registry of IEEE 802 identifiers including OUIs and EtherTypes.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — how IPv4 addresses are mapped to MAC addresses for frame delivery.
