---
title: Ethernet Frames
aliases:
  - Ethernet Frame Structure
  - IEEE 802.3 Frames
  - Ethernet II Frames
tags:
  - packet-analysis
  - ethernet
  - data-link
  - ieee-802-3
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Ethernet Frames

> [!info]+ Key idea
>
> The Ethernet frame is the outermost envelope of most local network traffic. It carries the source and destination MAC addresses, a field that identifies the protocol inside, and a checksum that detects corruption. Reading the frame correctly is the first step in every packet analysis because every higher-layer packet is wrapped inside one.

## Standards and terminology

Ethernet was invented in the 1970s and later standardised as IEEE 802.3. The frame format that dominates modern local area networks is informally called Ethernet II or DIX Ethernet, after the companies that defined it. IEEE 802.3 also defined a variant with a length field and a come-from logical link control header, but Ethernet II is what an analyst sees almost everywhere. The official reference is the current IEEE 802.3 standard, and a concise summary appears in RFC 894 for IP over Ethernet.

A frame is the protocol data unit of the data link layer. The fields described in this note are added by the sending network interface and removed by the receiving one. Above Ethernet sits the network layer, usually IPv4 or IPv6, and the EtherType field tells the receiver which one to expect. The encapsulation relationship is shown below.

```mermaid
flowchart TD
    PAY["Higher-layer payload such as an IP packet"]
    ETH["Ethernet header with destination MAC source MAC and EtherType"]
    FCS["Frame check sequence trailer for error detection"]
    PRE["Preamble and start of frame delimiter on the wire"]
    PAY --> ETH
    ETH --> FCS
    PRE --> ETH
```

The preamble and start of frame delimiter are physical-layer symbols used for synchronisation and are usually not shown by a packet analyser. The frame check sequence is a trailer added at the end. Analysers show the header and payload; whether they show the FCS depends on the capture driver and hardware, because many network interface cards strip it before passing the frame upward.

## The Ethernet II frame field table

The table below lists the fields of an Ethernet II frame in the order they appear. The sizes are in bytes and come from IEEE 802.3 and RFC 894. An empty field value such as padding is described rather than invented.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Preamble | 7 | Alternating ones and zeros used by the receiver to synchronise its clock; not exposed to the analyser |
| Start of frame delimiter | 1 | The byte 0xAB marking the end of the preamble; not exposed to the analyser |
| Destination MAC address | 6 | The six-byte hardware address of the intended recipient, or a multicast or broadcast address |
| Source MAC address | 6 | The six-byte hardware address of the sender; the first three bytes are the vendor OUI |
| EtherType or length | 2 | If the value is 0x0600 or greater it is an EtherType identifying the payload protocol; if less it is a length in IEEE 802.3 |
| Payload | 46 to 1500 | The encapsulated higher-layer packet, padded with zeros if shorter than the minimum |
| Frame check sequence | 4 | A 32-bit cyclic redundancy check computed over the frame and used to detect corruption |

The minimum payload of 46 bytes exists because Ethernet requires a minimum frame size of 64 bytes from destination MAC through FCS. This minimum originally ensured that a collision could be detected while the sender was still transmitting. Short frames that fail this requirement are called runts. Frames larger than the maximum are called giants.

> [!note]+ Reading EtherType values
>
> Common EtherType values are 0x0800 for IPv4, 0x86DD for IPv6, 0x0806 for ARP, and 0x8100 for IEEE 802.1Q VLAN tagging. A capture tool uses this field to choose the next dissector. If the value is wrong or unexpected, decoding will fail or be misleading. The official registry is maintained by the IEEE and is summarised in the IANA EtherType list.

## VLAN tagging and the 802.1Q extension

When a frame carries a VLAN tag, an extra four bytes are inserted between the source MAC address and the EtherType. The first two bytes are the tag protocol identifier, normally 0x8100, and the next two bytes contain a priority code point, a drop eligible indicator, and a 12-bit VLAN identifier. The original EtherType follows. This is defined in IEEE 802.1Q.

A defender should understand that a tagged frame appears different in a capture depending on whether the capture point sees the tag. On a trunk link tags are present; on an access link the switch normally removes them. VLAN hopping attacks exploit misconfigured trunk links by sending tagged frames that a switch forwards into a VLAN the sender should not reach. Detection relies on switch configuration review and on looking for unexpected 0x8100 values in captures from access ports.

## Normal versus abnormal behaviour

Normal Ethernet behaviour is orderly. A host sends a frame with its own source MAC address and the destination MAC address of the next hop, which is typically the default gateway for off-subnet traffic. A switch learns which MAC address appears on which port and forwards the frame only out that port. Broadcast frames, addressed to FF:FF:FF:FF:FF:FF, are sent to every port in the VLAN. The frame check sequence is valid. Frame sizes fall between the minimum and maximum.

Abnormal behaviour takes several distinct forms, and each has a different meaning.

- Runts are frames shorter than 64 bytes with an invalid checksum. They often indicate collisions, a failing cable, or a faulty interface.
- Giants are frames larger than the maximum allowed size. They may indicate a misconfigured device that supports jumbo frames on a path that does not, or a deliberate attempt to overflow a parser.
- CRC errors mean the frame check sequence does not match the contents. Occasional errors suggest physical problems such as poor cabling or electrical interference. A sudden burst may indicate a damaged cable or a faulty transceiver.
- An excessive rate of broadcast or multicast frames may indicate a broadcast storm, a misconfigured loop, or a flooding attack.
- Frames with a source MAC address that does not belong to the port they arrive on may indicate MAC spoofing.
- Frames with impossible or reserved addresses, such as a source address with the multicast bit set, are malformed.

> [!important]+ Corruption versus attack
>
> A CRC error is not proof of an attack. Physical layer problems are a far more common cause. Investigate cabling, interfaces, and duplex settings before assuming malice. Conversely, a perfectly formed frame can still be malicious, so a clean checksum does not imply safety.

## How attackers abuse Ethernet

Ethernet was designed for trust, not security. Several well-known attacks exploit that trust.

MAC flooding, also called a CAM table overflow, sends a huge number of frames with different forged source MAC addresses. The switch has a finite content addressable memory table that maps MAC addresses to ports. When the table fills, the switch can no longer decide where to forward frames and begins flooding them out of every port. The attacker, running a sniffer in promiscuous mode, then sees traffic intended for other hosts. This attack is a classic way to defeat the privacy of a switched network. Detection is by monitoring the rate of new source MAC addresses per port and by alerting when a switch enters flooding behaviour. Remediation is port security, which limits the number of MAC addresses allowed on a port, and DHCP snooping with dynamic ARP inspection as described in [[MAC-Addresses]] and [[ARP-Packet]].

ARP spoofing works at a higher layer but manifests in Ethernet frames. An attacker sends forged ARP replies to associate their MAC address with another host's IP address, causing traffic to be delivered to the attacker. See [[ARP-Packet]] for the packet structure and detection methods.

VLAN hopping exploits trunk configuration. In switch spoofing, an attacker pretends to be a trunk port by negotiating the trunking protocol. In double tagging, the attacker sends a frame with two VLAN tags so that the first switch removes the outer tag and the second switch forwards the frame based on the inner tag. Detection includes alerting on DTP frames on access ports and reviewing trunk allowances. Remediation is to disable dynamic trunking on access ports, set them explicitly as access ports, and avoid using VLAN 1 for user traffic.

Ethernet frame injection and denial of service are possible on shared media and in some virtualised environments. An attacker with the ability to send raw frames can craft malformed lengths, invalid checksums, or floods of broadcast frames. The defensive response combines switch features such as storm control, rate limiting, and port security with monitoring of frame statistics.

> [!warning]+ Authorized lab only
>
> Demonstrate these attacks only in a private lab using owned switches or virtual switching, never on a production or third-party network. Flooding a real switch can cause an outage. Capture and analysis of the resulting frames should be done on a dedicated monitoring host. Always apply detection and remediation in the lab so the exercise teaches defence as well as offence.

## Defensive detection in practice

A defender looks for both switch-side signals and capture-side signals. On the switch, commands such as `show mac address-table` on Cisco devices or the equivalent on other vendors reveal whether a single port has learned an implausible number of MAC addresses. Port security logs record violations. Storm control counters show whether broadcast rates exceeded a threshold.

On the capture side, the analyst uses display filters and statistics. The following tshark commands work on a prepared capture file and illustrate the kind of checks that can be automated.

```bash
# Show protocol hierarchy so Ethernet and its children are visible
tshark -r lab.pcap -q -z io,phs

# Count frames by Ethernet source address, largest talkers first
tshark -r lab.pcap -q -z endpoints,eth

# List all broadcast and multicast destination addresses
tshark -r lab.pcap -Y "eth.dst == ff:ff:ff:ff:ff:ff || eth.addr[0] & 1" -T fields -e frame.number -e eth.src -e eth.dst
```

`tshark -r` reads a capture file, `-q` suppresses the per-packet output, and `-z` invokes a statistics window. The `io,phs` window prints the protocol hierarchy, which is useful for confirming which protocols are carried inside Ethernet. `endpoints,eth` ranks Ethernet endpoints by traffic. The display filter in the third command looks for the broadcast address or a destination whose first byte has the low bit set, which indicates multicast. Note that display filter syntax differs from capture filter syntax, a distinction explained in [[Packet-Filtering-Fundamentals]].

> [!tip]+ Illustrative output
>
> Real command output depends entirely on the capture. The commands above are correct for a typical tshark 4.x installation, but the values printed will differ. Label any output you save as illustrative and record the tshark version used.

## Python inspection of Ethernet frames

Both Scapy and dpkt can read a pcap file and report Ethernet fields. The two libraries are compared in [[PCAP-Analysis]], and larger automation is in [[Packet-Analysis-Automation]]. Here is a focused Scapy example that lists the first bytes of each frame.

```python
from scapy.all import rdpcap, Ether

packets = rdpcap("lab.pcap")
for pkt in packets[:20]:
    if Ether in pkt:
        eth = pkt[Ether]
        print(eth.src, eth.dst, hex(eth.type))
```

`rdpcap` loads the file into memory, which is fine for small captures but unsuitable for large ones. `Ether in pkt` checks whether the frame has an Ethernet layer. The fields `src`, `dst`, and `type` are the source MAC, destination MAC, and EtherType. Scapy prints MAC addresses in human-readable form and the EtherType as an integer.

The equivalent with dpkt is leaner and streams from a file handle.

```python
import dpkt

with open("lab.pcap", "rb") as fh:
    reader = dpkt.pcap.Reader(fh)
    for ts, buf in reader:
        eth = dpkt.ethernet.Ethernet(buf)
        print(eth.src.hex(), eth.dst.hex(), hex(eth.type))
```

`dpkt.pcap.Reader` yields a timestamp and a raw byte buffer for each frame. `dpkt.ethernet.Ethernet` parses that buffer. MAC addresses appear as bytes, so `.hex()` converts them to readable text. The `ts` variable holds the timestamp and is unused here, but is essential for timeline work in [[Network-Forensics-Packets]].

## Advanced considerations

At high speeds the frame check sequence may be offloaded. Many network interface cards compute and validate the CRC in hardware and strip it before the driver sees the frame. A packet analyser on such a host may report no FCS errors even when the wire had them. To see physical errors reliably, collect statistics from the card with `ethtool -S` as described in [[Packet-Capture-Linux]].

Jumbo frames carry a payload larger than 1500 bytes, commonly up to 9000 bytes. They reduce the number of frames needed for large transfers and are useful on storage networks, but every device on the path must support them. An analyst who sees a sudden change in frame size distribution should check for a configuration change before suspecting an attack.

Tunnels and overlays add extra Ethernet headers. In VXLAN and other overlay technologies, an inner Ethernet frame is carried inside UDP and IP. A capture on the underlay shows the outer frame, while a capture at the virtual switch shows the inner one. Recognising which one you are looking at prevents misread MAC addresses and EtherTypes.

## Worked example: reading an Ethernet frame

The following example is illustrative and uses made-up addresses only to show the method. Imagine a captured frame whose first fourteen bytes are:

```text
ff:ff:ff:ff:ff:ff 00:11:22:33:44:55 08:06
```

Reading left to right, the first six bytes are the destination. All ones is the broadcast address, so this frame is intended for every station on the local segment. The next six bytes are the source, a unicast address whose OUI is 00:11:22. The final two bytes, 08 06, are the EtherType 0x0806, which identifies ARP. A dissector therefore hands the rest of the frame to the ARP parser, as described in [[ARP-Packet]].

If the last two bytes had been 08 00 instead, the payload would be IPv4. If they had been 86 dd, it would be IPv6. If the value had been 81 00, the frame would carry a VLAN tag, and the real EtherType would be four bytes later. This single field is the most important thing to read correctly in an Ethernet frame, because every later decoding decision depends on it.

The end of the frame is equally informative. A frame with a payload shorter than 46 bytes has been padded, and a frame shorter than 64 bytes in total is a runt. A giant frame exceeds the maximum allowed size. Many drivers strip the frame check sequence before the frame reaches the analyser, so the absence of a four-byte trailer in the decoded view is usually normal and does not mean the checksum was invalid; see [[Packet-Capture-Linux]] for the offloading detail.

A practical habit is to display the frame length column alongside the protocol column. A burst of very short frames with a broadcast destination often indicates a control protocol such as ARP, while a mix of lengths near the maximum suggests bulk data transfer. Filtering on length and destination together is a quick way to separate control-plane noise from user traffic, using the display filter syntax in [[Packet-Filtering-Fundamentals]].

## Where to go next

Read [[MAC-Addresses]] for the structure and security of the addresses in these frames, [[ARP-Packet]] for the protocol that maps IP addresses to them, and [[Packet-Capture-Linux]] for how frames reach your tool. The authoritative background on the data link layer is in `01-Networking-Fundamentals/`.

## References

- [IEEE 802.3 Standard](https://standards.ieee.org/ieee/802.3/6803/) — IEEE Standards Association, current. Accessed 2026-11-25.
- [RFC 894: A Standard for the Transmission of IP Datagrams over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc894) — IETF, 1984. Accessed 2026-11-25.
- [IEEE 802.1Q Bridges and Bridged Networks](https://standards.ieee.org/ieee/802.1Q/11352/) — IEEE Standards Association, current. Accessed 2026-11-25.
- [IANA EtherType Numbers](https://www.iana.org/assignments/ieee-802-numbers/ieee-802-numbers.xhtml) — IANA, current. Accessed 2026-11-25.
- [Wireshark: Ethernet Dissector](https://www.wireshark.org/docs/dfref/e/eth.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
