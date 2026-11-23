---
title: Understanding Ethernet Frames
aliases:
  - Ethernet Frame Analysis
  - Reading Ethernet Headers in Wireshark
  - Ethernet II Frames
tags:
  - networking
  - wireshark
  - lab
  - ethernet
  - layer-2
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Understanding Ethernet Frames

> [!info]+ Key idea
>
> Every packet that leaves your network card is wrapped in an Ethernet frame, and the first thing Wireshark decodes is that frame. Reading the destination MAC, source MAC, and EtherType fields tells you who sent the frame, who should receive it, and what protocol is inside.

## Objective

By the end of this lab you will locate and interpret the Ethernet header in a captured frame. You will explain how MAC addresses, EtherType, and the frame size check fit together, and why Wireshark sometimes shows a VLAN tag.

## Prerequisites

Read these theory notes first:

- [[Data-Link-Layer]] — the layer that delivers frames across a single local network.
- [[MAC-Addressing]] — the hardware addresses used in Ethernet headers.
- [[Data-Encapsulation-and-Decapsulation]] — how an IP packet is placed inside a frame.
- [[PDUs-Protocol-Data-Units]] — why the layer-2 unit is called a frame.
- [[Switch]] — how switches use MAC addresses to forward frames.

You should also be comfortable starting a short capture as described in [[Capturing-Network-Traffic]].

## Lab Environment

Use your own computer on your own local network, or a personal virtual machine on an internal virtual network. Generate only ordinary traffic such as a ping to your default gateway.

> [!warning]+ Authorized use only
>
> Capture only where you own the network or have written permission. On a shared network, remember that frames from other users can appear in your capture. Keep the capture short and store it locally.

## Step-by-Step Procedure

1. Start Wireshark and begin a short capture on your main interface, following the method in [[Capturing-Network-Traffic]]. Do not set a capture filter for this lab so you get a mix of protocols.
2. Run `ping 192.168.1.1` (or your own gateway address) from a terminal, then stop the capture after a few seconds.
3. In the display filter bar, type `arp or icmp` and press Enter. This narrows the view to frames that are easy to interpret.
4. Select the first ARP request in the packet list.
5. In the packet details pane, expand "Ethernet II". You will see the destination, source, and type fields.
6. Click each field in turn and watch the packet bytes pane highlight the corresponding bytes. Confirm that a 6-byte MAC address occupies six byte positions.
7. Note the destination MAC `ff:ff:ff:ff:ff:ff` on the ARP request. This is the broadcast address, meaning every device on the local network should inspect the frame.
8. Select an ICMP frame instead and expand "Ethernet II" again. Compare the destination MAC with the ARP request. It should now be a specific unicast address such as `00:1a:2b:3c:4d:5e`.
9. Check the Type field on both frames. `0x0806` means ARP; `0x0800` means IPv4. If your network uses IPv6 you will also see `0x86dd`.
10. Look at the Length column in the packet list. A normal small frame is 60 or 64 bytes, and large frames approach 1514 bytes. If you see `802.1Q Virtual LAN` in the details pane, your network uses VLAN tagging described below.
11. Save the capture as `ethernet-lab.pcapng`.

The structure you are inspecting is shown below.

```mermaid
flowchart LR
    A[Destination MAC - 6 bytes] --> B[Source MAC - 6 bytes]
    B --> C[EtherType - 2 bytes]
    C --> D[Payload - 46 to 1500 bytes]
    D --> E[Frame Check Sequence - 4 bytes]
```

Wireshark normally does not show the preamble (a pattern of 7 bytes plus a 1-byte start delimiter that synchronizes the receiver) or the frame check sequence, because the network card usually removes them before the frame reaches the capture driver. The bytes you see start at the destination MAC.

## Commands and Filters

Display filters for focusing on Ethernet fields:

```text
eth                                    # show all frames with an Ethernet header
eth.type == 0x0800                     # show frames carrying IPv4
eth.type == 0x0806                     # show frames carrying ARP
eth.dst == ff:ff:ff:ff:ff:ff           # show only broadcast frames
eth.src == 00:1a:2b:3c:4d:5e           # show frames from one MAC address
eth.addr == 00:1a:2b:3c:4d:5e          # show frames where it is source OR destination
vlan                                   # show frames carrying a VLAN tag
```

The `eth.type` filter is the most useful one here because it reveals what is inside the frame. `eth.addr` has the same two-direction behaviour as `ip.addr`: it matches both source and destination.

Capture filters in BPF syntax, for comparison:

```text
ether proto 0x0800                     # record only IPv4 frames
ether host 00:1a:2b:3c:4d:5e           # record frames to or from that MAC
broadcast                              # record only broadcast frames
multicast                              # record only multicast frames
```

BPF uses the keyword `ether` for link-layer fields, while Wireshark display filters use `eth`. This is a frequent source of typos.

## Expected Observations

For an ARP request, the details pane should resemble:

| Field in Ethernet II | Example value | Meaning |
|---|---|---|
| Destination | `Broadcast (ff:ff:ff:ff:ff:ff)` | Sent to every device on the local network. |
| Source | `00:1a:2b:3c:4d:5e` | The MAC address of your own interface. |
| Type | `0x0806` (ARP) | The payload is an ARP message. |

For the following ICMP echo request:

| Field in Ethernet II | Example value | Meaning |
|---|---|---|
| Destination | `00:11:22:33:44:55` | The gateway's MAC address, learned through ARP. |
| Source | `00:1a:2b:3c:4d:5e` | Still your own interface. |
| Type | `0x0800` (IPv4) | The payload is an IP packet. |

In the bytes pane, the first six bytes of the ARP request are `ff ff ff ff ff ff`, followed by your six-byte source MAC. The next two bytes are `08 06`. On the ICMP frame those last two bytes become `08 00`.

If the details pane includes a line named "802.1Q Virtual LAN", a four-byte VLAN tag has been inserted between the source MAC and the EtherType. The tag carries a VLAN identifier (a number that separates logical networks on the same physical cabling) and a priority value. The real EtherType then appears inside the tag, so your `eth.type == 0x0800` filter still works.

## Explanation of Results

An Ethernet frame is the layer-2 envelope described in [[PDUs-Protocol-Data-Units]] and [[Data-Link-Layer]]. The destination MAC answers "who should process this?", the source MAC answers "who sent it?", and the EtherType answers "what language is the payload written in?". [[MAC-Addressing]] explains where these 48-bit addresses come from and why the first bytes identify the manufacturer.

The broadcast destination on the ARP request is necessary because the sender does not yet know the target's MAC address. As [[ARP]] describes, the sender asks every device and the owner replies with its unicast MAC address. Once that answer is cached, the later ICMP frame uses a specific destination MAC, which is why the two frames look different.

The minimum payload of 46 bytes exists because early Ethernet required a minimum frame length of 64 bytes for reliable collision detection. Short payloads are padded, which is why small frames in Wireshark often show a length of 60 bytes before the frame check sequence. Modern switched full-duplex Ethernet no longer needs collision detection, but the size rules remain for compatibility.

> [!note]+ Why Wireshark hides the checksum
>
> Many network cards verify the frame check sequence (a mathematical check used to detect corrupted frames) in hardware and discard bad frames before Wireshark sees them. If you want to see corrupt frames you need a capture setup that supports it, which is beyond this lab.

## Learning Outcomes

- [ ] Located the Ethernet II section in the packet details pane.
- [ ] Identified destination MAC, source MAC, and EtherType and matched them to raw bytes.
- [ ] Explained the difference between a broadcast frame and a unicast frame.
- [ ] Recognised common EtherType values `0x0800`, `0x0806`, and `0x86dd`.
- [ ] Described what a VLAN tag adds to a frame.

## References

- [RFC 894: A Standard for the Transmission of IP Datagrams over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc894) — how IPv4 packets are carried in Ethernet frames.
- [Wireshark Wiki: Ethernet](https://wiki.wireshark.org/Ethernet) — Ethernet display filters and dissection notes.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/ChUseMainWindowSection.html) — working with the packet details and bytes panes.
- [IEEE 802.3 standard overview](https://standards.ieee.org/ieee/802.3/1045/) — the official Ethernet standard page.
- [Wireshark display filter reference](https://www.wireshark.org/docs/dfref/) — authoritative list of field names such as `eth.type` and `eth.addr`.
