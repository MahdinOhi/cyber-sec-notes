---
title: MAC Addresses
aliases:
  - Media Access Control Addresses
  - Hardware Addresses
  - OUI
tags:
  - packet-analysis
  - ethernet
  - mac-address
  - data-link
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# MAC Addresses

> [!info]+ Key idea
>
> A MAC address is the hardware identifier used to deliver a frame from one network interface to the next on the same local network. It is six bytes long, divided into a vendor prefix and a device-specific suffix, and it determines whether a frame is unicast, multicast, or broadcast. Because switches make forwarding decisions from these addresses, manipulating them is a common way to intercept or disrupt local traffic.

## What a MAC address is

MAC stands for Media Access Control, the sublayer of the data link layer that decides which device may transmit and how frames are addressed. The address itself is defined by IEEE 802. The most common form is 48 bits, written as six groups of two hexadecimal digits separated by colons or hyphens, for example 00:1A:2B:3C:4D:5E. A 64-bit form called EUI-64 exists and is used in some technologies such as IPv6 interface identifier derivation, but Ethernet uses the 48-bit form.

The 48 bits are split into two halves with special meaning in the first byte.

- The first three bytes are the Organizationally Unique Identifier, abbreviated OUI. The IEEE assigns OUIs to manufacturers. A lookup of the OUI reveals the vendor of the interface, although the vendor name alone never proves the device type because software can change the address.
- The last three bytes are assigned by the manufacturer and are intended to be unique within that vendor's production.

Two bits inside the first byte carry special flags. These are described in the field table below. When you read a MAC address in a capture, the first byte therefore tells you more than just part of the vendor code.

## The address bit field table

The table below is based on IEEE 802 and the address conventions used in Ethernet frames. Bit numbering is shown from the most significant bit of the first byte, which is the convention used when the address is transmitted least significant byte first on the wire.

| Component | Size | Purpose and normal value |
|---|---:|---|
| OUI | 24 bits | Vendor identifier assigned by IEEE, occupying the first three bytes |
| Individual or group bit | 1 bit, least significant bit of first byte | Zero for an individual unicast address, one for a group multicast address |
| Universal or local bit | 2nd least significant bit of first byte | Zero for a universally administered address burned in by the manufacturer, one for a locally administered address |
| NIC specific | 24 bits | Device identifier assigned by the vendor, occupying the last three bytes |
| Broadcast address | Special value | FF:FF:FF:FF:FF:FF, reserved as the destination for all stations on the local network |

Consider the example 00:1A:2B:3C:4D:5E. The first byte is 0x00, whose two least significant bits are both zero. That means it is a unicast address and a universally administered one, and its OUI is 00:1A:2B. If the first byte were 0x02, the local bit would be set, indicating a locally administered address. If it were 0x01, the group bit would be set, indicating multicast.

> [!note]+ Why the local bit matters
>
> Operating systems and hypervisors set the locally administered bit when they generate a random or virtual MAC address, so a capture can often reveal whether an address was assigned by a manufacturer or created by software. This is a clue, not proof, because any value can be forged with raw sockets.

## How switches use MAC addresses

A switch learns. When a frame arrives on a port, the switch records the source MAC address and associates it with that port in its content addressable memory table, often shortened to CAM table or MAC address table. When a frame must be forwarded, the switch looks up the destination MAC address in that table and sends the frame only out the learned port. If the address is unknown, the switch floods the frame out of all ports in the VLAN except the incoming one. Entries age out after a period of inactivity, commonly a few minutes, so the table adapts when devices move.

This learning behaviour is efficient but creates the conditions for abuse. The table is finite, and it trusts the source addresses it sees. An attacker who can send frames can poison it. The frame structure that carries these addresses is described in [[Ethernet-Frames]].

```mermaid
flowchart TD
    FRAME["Frame arrives at a switch port"]
    LEARN["Switch records source MAC and port in its CAM table"]
    LOOK["Switch looks up destination MAC in the table"]
    KNOWN["Destination known, forward only to the learned port"]
    UNKNOWN["Destination unknown, flood to all ports in the VLAN"]
    AGE["Entries expire after an inactivity timer"]
    FRAME --> LEARN
    LEARN --> LOOK
    LOOK --> KNOWN
    LOOK --> UNKNOWN
    KNOWN --> AGE
    UNKNOWN --> AGE
```

The diagram shows why a full CAM table is dangerous. When there is no room to store new entries, the switch behaves as if every destination is unknown and floods frames, which is exactly what a MAC flooding attacker wants.

## Normal versus abnormal behaviour

In a healthy local network, each physical port sees a small, stable set of source MAC addresses. End hosts use their burned-in address or a consistent virtual address. The switch learns these addresses and forwards frames efficiently. Broadcast frames are a small fraction of total traffic, and the rate of new MAC addresses appearing is low after the network has converged.

Abnormal patterns include the following.

- A single port suddenly sources hundreds or thousands of different MAC addresses in a short time. This is the signature of CAM table overflow, also called MAC flooding.
- A MAC address appears on two different ports at nearly the same time. This may indicate a loop, a virtual machine migration, or spoofing.
- The same IP address is associated with different MAC addresses over a short interval, which suggests ARP poisoning or a duplicate address.
- A source MAC address has the multicast bit set, or a broadcast address appears as a source. Both are invalid for ordinary traffic.
- An unexpectedly high rate of frames from locally administered addresses may indicate privacy randomisation or deliberate spoofing.

> [!important]+ Randomisation is not always malicious
>
> Modern operating systems randomise MAC addresses when probing Wi-Fi networks to protect user privacy, and virtual machines use locally administered addresses by design. An analyst must know the environment before treating a locally administered address as evidence of an attack. Correlate with the device inventory and with 802.11 monitoring where relevant.

## How attackers abuse MAC addresses

The three principal attacks are spoofing, flooding, and randomisation used to evade tracking.

MAC spoofing means changing the source MAC address of frames to impersonate another device or to hide the real hardware address. On Linux this can be done with `ip link set dev eth0 address 00:11:22:33:44:55`, which requires administrative privileges. An attacker may spoof the MAC address of an authorized device to bypass port security that filters on a single address, or to take over an IP address after sending a forged ARP reply. Because switches trust source addresses, spoofing is straightforward on a network that lacks controls.

MAC flooding, described earlier, overwhelms the CAM table so that the switch floods traffic to all ports. A packet analyser on the attacker's port then captures conversations that should not be visible. The attack is noisy and can degrade the network, which makes it detectable.

MAC randomisation is used defensively by operating systems but can also be used by an attacker to rotate identities and avoid address-based blocking. In wireless networks, an attacker may change the MAC address between bursts of deauthentication or probe requests so that a simple block rule becomes ineffective.

> [!warning]+ Authorized lab only
>
> Perform these demonstrations in a private lab with owned switches and virtual machines, on ranges such as 192.168.56.0/24. Never flood a production switch, never impersonate a device on a network you do not own, and never use these techniques to observe third-party traffic. Apply and verify the defensive controls in the same lab.

## Detection and remediation

Detection is strongest at the switch, because the switch is where learning happens.

- Port security limits the number of valid MAC addresses on a port and can shut the port or drop frames when the limit is exceeded. A violation log is a direct indicator of flooding or spoofing.
- DHCP snooping builds a binding table of MAC address, IP address, lease time, and port for trusted DHCP clients. Dynamic ARP inspection uses that table to validate ARP packets, which indirectly protects MAC address integrity. See [[DHCP-Packet]] and [[ARP-Packet]].
- Switch logs and SNMP traps should alert on MAC address moves, CAM table full conditions, and port security violations.
- On the host, `ip link show` reveals the current MAC address, and comparing it with an asset inventory can reveal unauthorised changes. On Windows, the equivalent is the network adapter advanced properties or the `getmac` command.

Capture-based detection complements switch telemetry. An analyst can count distinct source MAC addresses per port over a sliding window and alert on a sharp rise. The following tshark command ranks MAC endpoints by frame count, which helps identify an unusual talker, while a Scapy script can compute the rate of new addresses over time.

```bash
# Rank Ethernet endpoints by number of frames
tshark -r lab.pcap -q -z endpoints,eth

# Show frames whose source address has the local bit set in the first byte
tshark -r lab.pcap -Y "eth.src[0] & 2" -T fields -e frame.time_relative -e eth.src -e eth.dst
```

The first command prints a conversation-style endpoint table. The second uses a bitwise display filter: `eth.src[0]` is the first byte of the source address and `& 2` tests the locally administered bit. The filter syntax is display filter syntax, not capture filter syntax, as explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, Ether
from collections import defaultdict

counts = defaultdict(int)
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if Ether in pkt:
            counts[pkt[Ether].src] += 1

for mac, n in sorted(counts.items(), key=lambda item: item[1], reverse=True)[:10]:
    print(f"{mac}: {n} frames")
```

`PcapReader` streams packets without loading the whole file, which matters for large captures. `defaultdict` simplifies counting. The result shows the ten busiest source addresses; a MAC flooding capture would show one address or a few addresses with very high counts, or an enormous number of distinct addresses depending on the attack variant. This script is a small illustration; full automation patterns are in [[Packet-Analysis-Automation]].

## Practical lab workflow

An effective lab for this topic uses two Linux virtual machines on an internal network and a managed virtual switch or a small physical switch owned by the lab.

1. Record the baseline MAC address of each lab host with `ip link show`.
2. Generate ordinary traffic with `ping` and a local web request, and capture it with tcpdump as described in [[Packet-Capture-Linux]].
3. Verify in the capture that source addresses match the recorded baseline and that the OUI bytes make sense for the virtual adapter vendor.
4. Enable port security or an equivalent limit on the switch, then change one host's MAC address with `ip link set` and confirm that the control triggers.
5. Capture a generated flood of crafted frames and verify that the detection filter or script identifies the anomaly.
6. Remove the configuration changes and restore original addresses during cleanup.

Every step should be documented with the command used, the observed output, and the detection signal. Report templates for this kind of exercise are in `09-Tool-Usage-Templates/` of this module, which is reached by path as `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/`.

## Advanced considerations

In virtualised and container environments, MAC addresses are assigned by the hypervisor or the container runtime and can change when a workload moves. A detection rule that assumes a fixed mapping between a port and a MAC address will generate false positives in such environments. Analysts should integrate their rules with inventory data from the virtualisation platform.

MAC addresses also appear in IPv6. The Stateless Address Autoconfiguration mechanism can derive a 64-bit interface identifier from a 48-bit MAC address by inserting a fixed value and flipping the universal or local bit, a topic covered from the packet perspective in [[IPv6-Packet]]. Privacy extensions deliberately randomise the identifier, which breaks the old assumption that an IPv6 address reveals a device's MAC address.

Hardware offloading can hide the source address that an analyser sees. In tunnel and overlay networking, the outer frame uses the MAC addresses of the physical hosts while the inner frame uses the addresses of the virtual workloads. Knowing which capture point you are using is essential before drawing conclusions about a MAC address.

## Common mistakes and misconceptions

New analysts often assume that a MAC address identifies a specific physical device permanently. It does not. Software can change the address, virtual machines receive generated addresses, and privacy features rotate them. An address is a claim made in a frame header, not a verified identity. Treating it as proof of identity is the most common error in this area.

A second mistake is reading the OUI as a reliable device type. The vendor prefix is assigned to an organisation, but it does not prove that the frame came from a product made by that organisation, because any value can be written into the header. A printer OUI on a laptop may indicate a spoofed address, a virtual adapter using a borrowed prefix, or a network appliance that uses another vendor's components. Use the OUI as a lead, not a conclusion.

A third mistake is assuming that a locally administered address is suspicious. The bit is set by design on many virtual and randomised addresses, including those generated by operating systems for privacy. On a network with many virtual machines or mobile clients, locally administered addresses are normal. They become interesting only when they appear on a port where they are not expected or when the rate of change is unusual, as described in the detection discussion above.

A fourth mistake is confusing broadcast and multicast. Broadcast uses the all-ones address and reaches every station in the broadcast domain. Multicast uses a group address and reaches only stations that have joined that group, subject to switch snooping. A high rate of multicast is not necessarily a flood; it may be a discovery protocol or a video stream. Conversely, a high rate of broadcast is more often a loop or a misconfiguration than an attack.

Finally, analysts sometimes assume that a switch always confines traffic to the destination port. Unknown destinations, flooding after a CAM table overflow, and mirror ports all break that assumption. This is why promiscuous capture can still reveal traffic on a switched network under the right conditions, a point explained in [[Packet-Capture-Linux]] and exploited in the attacks described above.

## Where to go next

Read [[Ethernet-Frames]] for the frame fields that carry these addresses, [[ARP-Packet]] for the protocol that binds an IP address to a MAC address, and [[DHCP-Packet]] for how an address assignment is recorded. Defensive architecture is discussed in `03-Network-Security/`.

## References

- [IEEE 802: Local and Metropolitan Area Networks Overview](https://standards.ieee.org/ieee/802/6134/) — IEEE Standards Association, current. Accessed 2026-11-25.
- [IEEE 802.3 Standard](https://standards.ieee.org/ieee/802.3/6803/) — IEEE Standards Association, current. Accessed 2026-11-25.
- [RFC 7042: IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc7042) — IETF, 2013. Accessed 2026-11-25.
- [IANA OUI and Company ID Assignments](https://standards.ieee.org/products-programs/regauth/oui/) — IEEE Registration Authority, current. Accessed 2026-11-25.
- [Wireshark: Ethernet Dissector](https://www.wireshark.org/docs/dfref/e/eth.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Cisco: Port Security Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/port_security.html) — Cisco Systems, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
