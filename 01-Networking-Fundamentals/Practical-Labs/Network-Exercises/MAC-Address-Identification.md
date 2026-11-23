---
title: MAC Address Identification — Exercises
aliases:
  - MAC Address Exercises
  - MAC Address Identification Practice
  - Ethernet Address Practice
tags:
  - networking
  - exercises
  - data-link-layer
  - ethernet
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# MAC Address Identification — Exercises

> [!info]+ Key idea
>
> A MAC address is a 48-bit hardware address, and two bits in its first byte tell you whether it is unicast or multicast and whether it was assigned by a manufacturer or changed locally. These exercises make you read those bits directly instead of guessing. Review [[MAC-Addressing]] and [[ARP-and-MAC-Resolution]] first.

## Instructions

Write your answers before opening the Solutions section at the end of the note.

1. For classification questions, always convert the first hexadecimal byte into 8 binary bits. Never guess from the hex digit alone.
2. Remember the bit positions: the last bit of the first byte is the Individual/Group bit, and the second-to-last bit is the Universal/Local bit.
3. For scenario questions, name the layer involved and explain what device uses the address.
4. Finish Foundation, then Intermediate, then Challenge before checking any answers.
5. Verify each answer by re-converting the binary back to hexadecimal.

> [!note]+ Hexadecimal quick reference
>
> Each hex digit represents 4 bits. `0` = `0000`, `1` = `0001`, `2` = `0010`, `4` = `0100`, `8` = `1000`, `A` = `1010`, `C` = `1100`, `F` = `1111`. A 48-bit MAC address is 12 hex digits, usually written in pairs separated by colons or hyphens. See [[MAC-Addressing]].

---

## Questions

### Foundation

1. How many bits and how many bytes long is a MAC address? In what two common formats is it written?

2. Convert the first hex byte of each address to binary and state whether the address is unicast or multicast using the Individual/Group bit: 00:0C:29:AA:BB:CC, 01:00:5E:00:00:01, 02:00:00:00:00:01, FF:FF:FF:FF:FF:FF.

3. What does the Individual/Group (I/G) bit tell you, and which bit of the first byte is it?

4. What does the Universal/Local (U/L) bit tell you, and which bit of the first byte is it?

5. State the broadcast MAC address and describe one situation in which a host sends a frame to it.

### Intermediate

6. For each first byte, give the 8-bit binary and classify the address as unicast or multicast and universal or local: `00`, `01`, `02`, `0C`, `FF`.

7. What is an OUI (Organizationally Unique Identifier), who assigns them, and which three bytes of a MAC address contain one? Name one OUI you have seen and the vendor it belongs to.

8. A frame has destination MAC 01:00:5E:00:00:01. What kind of address is it, and what is this specific address commonly used for?

9. A user changes the MAC address of a network card in the operating system settings. Which bit will usually change, and what is this practice called?

10. Explain in two or three sentences why a MAC address and an IP address are not interchangeable. Mention the scope of each.

### Challenge

11. Host A sends a frame with destination FF:FF:FF:FF:FF:FF on an Ethernet LAN with 20 devices. Which devices accept the frame for further processing, and what does a switch do with it?

12. The address 0C:29:AA:BB:CC:DD looks similar to the VMware OUI 00:0C:29. Using binary, prove whether 0C:29:AA:BB:CC:DD is universally administered or locally administered.

13. A switch builds a MAC address table by reading source MAC addresses, while a host builds an ARP cache by reading ARP replies. Explain why both tables are needed and what each one is used for.

14. You see a frame whose source MAC is 00:0C:29:11:22:33 and destination MAC is 00:15:5D:44:55:66. Based on the OUIs, what can you reasonably infer about the two devices, and what can you not infer?

---

---

## Solutions

### Foundation — worked answers

1. A MAC address is 48 bits, which is 6 bytes or 12 hexadecimal digits. It is usually written as six two-digit groups separated by colons, as in `00:0C:29:AA:BB:CC`, or sometimes by hyphens, as in `00-0C-29-AA-BB-CC`. Some systems omit the separators entirely. See [[MAC-Addressing]].

2. Method: convert only the first hex byte, then read bit 0 (the rightmost bit) for the I/G bit.

   | First byte | Binary | I/G bit | Result |
   |---|---|---|---|
   | `00` | `00000000` | 0 | unicast |
   | `01` | `00000001` | 1 | multicast |
   | `02` | `00000010` | 0 | unicast |
   | `FF` | `11111111` | 1 | multicast (the broadcast address is a special multicast case) |

3. The I/G bit says whether the address identifies one device (Individual, bit = 0) or a group of devices (Group, meaning multicast, bit = 1). It is the least significant bit, bit 0, of the first byte of the address.

4. The U/L bit says whether the address was assigned universally by a manufacturer (Universal, bit = 0) or configured locally by software or an administrator (Local, bit = 1). It is bit 1 of the first byte, the second bit from the right. Note that the bit numbering is unusual: bit 0 is the rightmost bit, and the I/G bit is transmitted first on the wire. See [[MAC-Addressing]].

5. The broadcast MAC address is FF:FF:FF:FF:FF:FF. A host uses it when it needs every device on the local link to receive the frame, for example in an ARP request asking who owns a particular IPv4 address. See [[ARP]].

### Intermediate — worked answers

6. Method: convert the hex byte to binary, read bit 0 for I/G and bit 1 for U/L.

   | First byte | Binary | I/G (bit 0) | U/L (bit 1) | Classification |
   |---|---|---|---|---|
   | `00` | `00000000` | 0 | 0 | unicast, universal |
   | `01` | `00000001` | 1 | 0 | multicast, universal |
   | `02` | `00000010` | 0 | 1 | unicast, local |
   | `0C` | `00001100` | 0 | 0 | unicast, universal |
   | `FF` | `11111111` | 1 | 1 | multicast, local (broadcast is a special case) |

   Verification for the easy-to-misread value `0C`: decimal 12 = 8 + 4, so the pattern is `00001100`. The 4 sits in bit 2 and the 8 sits in bit 3; bits 1 and 0 are both 0. Writing out the bit columns like this is the safest way to avoid confusing `0C` with the locally administered `02` or `06`.

7. An OUI is the first 3 bytes (24 bits) of a MAC address. The IEEE Registration Authority assigns blocks of OUIs to manufacturers, who then assign the remaining 24 bits as unique serial numbers for each interface. A well-known example is VMware's 00:0C:29, used by many VMware virtual network adapters. Another is 00:15:5D for Microsoft Hyper-V virtual adapters. See [[MAC-Addressing]].

8. The first byte `01` is `00000001`, so the I/G bit is 1 and the address is multicast. The prefix 01:00:5E is the standard IPv4 multicast MAC prefix: the lower 23 bits of the IPv4 multicast address are copied into the lower 23 bits of the MAC address. The specific address 01:00:5E:00:00:01 corresponds to the IPv4 multicast group 224.0.0.1, which means "all systems on this subnet." See [[Unicast-Broadcast-Multicast-and-Anycast]] and [[IGMP]].

9. The U/L bit, bit 1 of the first byte, will usually change to 1. Turning on that bit marks the address as locally administered and prevents it from clashing with a manufacturer's globally unique address. The practice is called MAC spoofing or MAC randomisation, depending on context. Many operating systems randomise the MAC address for Wi-Fi probes to make device tracking harder.

10. A MAC address works at Layer 2 and only has meaning on the local link: it tells a switch which physical port to use for a frame. An IP address works at Layer 3 and is used end to end across many networks: routers use it to decide which network a packet should go to next. MAC addresses usually change at every hop, while the source and destination IP addresses normally stay the same end to end. Neither can replace the other because one solves local delivery and the other solves global routing. See [[MAC-Addressing]], [[IP]], and [[ARP-and-MAC-Resolution]].

### Challenge — worked answers

11. All 20 devices receive the frame because a broadcast is flooded out every port in the same VLAN, and each network card passes it up to its operating system because the destination matches the broadcast address. The switch does not learn from the broadcast destination, since it only learns source addresses. It floods the frame out all other ports in the same VLAN and does not forward it to other VLANs or across a router by default. Routers separate broadcast domains, which is why an ARP request never crosses one. See [[Switch]] and [[ARP]].

12. Method: write 0C in binary with the bit columns labelled.

    ```text
    Hex 0C = decimal 12 = 00001100
    Bit positions:  b7 b6 b5 b4 b3 b2 b1 b0
    Bits:            0  0  0  0  1  1  0  0
    ```

    Bit 0 (I/G) is 0, so the address is unicast. Bit 1 (U/L) is 0, so it is universally administered. The address 0C:29:AA:BB:CC:DD is therefore not a locally administered address. However, its OUI is 0C:29:AA, which is not the VMware OUI 00:0C:29; the familiar VMware bytes have been shifted by one position. The first byte determines the flags, and the first three bytes determine the vendor, so neither conclusion should be drawn from a rough visual resemblance.

13. The switch's MAC address table maps MAC addresses to physical ports so it can forward a frame out the correct port instead of flooding it. It is built from the source addresses of frames the switch sees. The host's ARP cache maps IPv4 addresses on the local network to MAC addresses so the host can build the Ethernet frame for a packet. Both are needed because they answer different questions: the switch asks "which port leads to this MAC address?" and the host asks "which MAC address owns this IP address?" See [[Switch]] and [[ARP]].

14. The source OUI 00:0C:29 belongs to VMware, so the sender is very likely a VMware virtual machine. The destination OUI 00:15:5D belongs to Microsoft Hyper-V, so the receiver is likely a Hyper-V virtual machine. Because the first bytes are 00, both addresses are universally administered unicast addresses. What you cannot infer is the operating system, the IP addresses involved, the application, or whether the frames are genuine: MAC addresses can be spoofed in software, and virtual machines can be assigned custom addresses. An OUI identifies the vendor of the network interface, not the identity of the machine using it.

---

## References

Internal theory notes in this vault:

- [[MAC-Addressing]] — MAC address format, OUI, and the I/G and U/L bits.
- [[ARP]] and [[ARP-and-MAC-Resolution]] — how IP addresses are resolved to MAC addresses.
- [[Switch]] — MAC address table learning and frame forwarding.
- [[Data-Link-Layer]] — the layer that uses MAC addresses for frame delivery.
- [[Unicast-Broadcast-Multicast-and-Anycast]] — why the I/G bit exists.

Primary sources:

- [IEEE 802-2014: IEEE Standard for Local and metropolitan area networks — Overview and Architecture](https://standards.ieee.org/ieee/802/5885/)
- [IEEE Registration Authority — Organizationally Unique Identifiers](https://standards.ieee.org/products-programs/regauth/)
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 1112: Host extensions for IP multicasting](https://www.rfc-editor.org/rfc/rfc1112) — defines the IPv4 multicast to Ethernet MAC mapping.
