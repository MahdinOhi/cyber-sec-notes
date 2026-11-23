---
title: Analyzing ARP
aliases:
  - ARP Lab
  - Observing ARP in Wireshark
  - ARP Request and Reply Analysis
tags:
  - networking
  - wireshark
  - lab
  - arp
  - layer-2
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing ARP

> [!info]+ Key idea
>
> ARP turns an IPv4 address into a MAC address using one broadcast request and one unicast reply. In this lab you will clear your ARP cache, watch that exchange happen, and read the answer directly from the ARP fields in Wireshark.

## Objective

By the end of this lab you will capture and interpret an ARP request/reply pair, identify the opcode and the sender and target address fields, and explain why the request is broadcast while the reply is unicast.

## Prerequisites

Read these theory notes first:

- [[ARP]] — the full protocol explanation, including message structure and security issues.
- [[ARP-and-MAC-Resolution]] — how ARP fits into IPv4 address resolution.
- [[MAC-Addressing]] — the hardware addresses carried in ARP fields.
- [[IPv4-Addressing]] — the numeric addresses being resolved.
- [[Default-Gateway]] — the local address your computer resolves most often.

You should also know how to start a capture from [[Capturing-Network-Traffic]].

## Lab Environment

Use your own computer or a personal VM on a network you control. Clearing an ARP cache is harmless: the entries are simply learned again when needed.

> [!warning]+ Authorized use only
>
> Capture only on a network you own or are authorized to monitor. Do not send forged ARP replies or run ARP spoofing tools, even in a lab, unless you have built a fully isolated virtual network and are following a dedicated security exercise. This lab only observes normal ARP behaviour.

## Step-by-Step Procedure

1. Find an IPv4 address on your local network to contact. Your default gateway is a good choice. On Windows run `ipconfig` and read "Default Gateway". On Linux run `ip route` and read the address after `default via`.
2. Clear your ARP cache so a fresh exchange is guaranteed. On Windows open Command Prompt as administrator and run `arp -d *`. On Linux run `sudo ip neigh flush all`. On macOS run `sudo arp -ad`.
3. Confirm the cache is empty with `arp -a` on Windows or `ip neigh` on Linux.
4. In Wireshark, open Capture → Options, set the capture filter to `arp`, and click Start.
5. From a terminal, ping the gateway address once or twice. On Windows use `ping 192.168.1.1`; on Linux use `ping -c 2 192.168.1.1`.
6. Stop the capture. You should see two ARP frames followed by nothing else, because the capture filter removed the ICMP packets.
7. Select the first frame. In the packet details pane expand "Address Resolution Protocol (request)".
8. Read the Opcode field. It should say `1 (request)`. Expand the sender and target fields and note that the target MAC address is all zeros.
9. Select the second frame. Confirm the Opcode is `2 (reply)` and that the sender MAC address now contains the gateway's real hardware address.
10. Verify the cache was updated by running `arp -a` again. The gateway IP should now have a matching physical address.
11. Save the capture as `arp-lab.pcapng`.

The exchange is shown below. The request reaches every host; only the owner of the target IP answers.

```mermaid
sequenceDiagram
    participant A as Your machine (192.168.1.10)
    participant LAN as Local network / switch
    participant G as Gateway (192.168.1.1)
    Note over A: ARP cache was cleared
    A->>LAN: ARP request, broadcast FF:FF:FF:FF:FF:FF<br/>Who has 192.168.1.1? Tell 192.168.1.10
    LAN->>G: Frame flooded out all ports in the VLAN
    Note over G: Target protocol address matches my IP
    G->>A: ARP reply, unicast to your MAC<br/>192.168.1.1 is at 00:11:22:33:44:55
    Note over A: Cache now holds IP to MAC mapping
```

The switch in the middle does not need IP addresses. It floods the broadcast frame as described in [[Switch]], then learns which physical port each MAC address lives on.

## Commands and Filters

Lab-only commands to clear and inspect the cache:

```bash
# Windows (Command Prompt as administrator)
arp -d *          # delete all ARP cache entries
arp -a            # display the ARP cache

# Linux
sudo ip neigh flush all   # clear the neighbour (ARP) cache
ip neigh                  # display the cache

# macOS
sudo arp -ad      # clear the ARP cache
```

These commands affect only your own machine and are safe on a lab computer. Flushing a production server's cache would cause a brief pause while entries are relearned, so do not do that outside the lab.

Capture filter in BPF syntax:

```text
arp                                   # record only ARP frames
```

Display filters in Wireshark syntax:

```text
arp                                   # show all ARP frames
arp.opcode == 1                       # show only requests
arp.opcode == 2                       # show only replies
arp.src.proto_ipv4 == 192.168.1.10    # show ARP sent by one IPv4 address
arp.dst.proto_ipv4 == 192.168.1.1     # show ARP asking about one IPv4 address
```

The opcode is the key field: 1 means request and 2 means reply. The `proto_ipv4` fields let you search by the IPv4 addresses carried inside ARP, which is different from `ip.addr` because ARP frames have no IP header.

## Expected Observations

The packet list should contain two rows similar to:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000000 | `00:1a:2b:3c:4d:5e` | Broadcast | ARP | Who has 192.168.1.1? Tell 192.168.1.10 |
| 2 | 0.002317 | `00:11:22:33:44:55` | `00:1a:2b:3c:4d:5e` | ARP | 192.168.1.1 is at 00:11:22:33:44:55 |

In the details pane of frame 1, the Ethernet destination is `ff:ff:ff:ff:ff:ff` and the EtherType is `0x0806`. There is no IPv4 section at all, which confirms ARP is not carried inside IP. The ARP section shows hardware type `1` (Ethernet), protocol type `0x0800` (IPv4), hardware size `6`, protocol size `4`, and opcode `1`.

The Sender MAC address field equals your own MAC address and the Sender IP address field equals your own IPv4 address. The Target MAC address field is `00:00:00:00:00:00` because that is the unknown value being asked for, while the Target IP address field holds `192.168.1.1`.

In frame 2 the roles are reversed in a useful way. The Sender MAC address field is now the gateway's real address, which is the answer you were looking for, and the Target MAC address field is your machine's address. The Ethernet destination is unicast, not broadcast.

In the packet bytes pane, the opcode appears as `00 01` in the request and `00 02` in the reply. If a device announces its own address without being asked, you may see a request where the sender IP and target IP are identical. That is a gratuitous ARP, described in [[ARP]].

## Explanation of Results

The two frames demonstrate the resolution process in [[ARP]]. A device that knows an IPv4 address but not the matching MAC address cannot build an Ethernet frame, because Ethernet delivery uses MAC addresses. The broadcast request reaches every device because the destination is the all-ones MAC address. Only the device whose IPv4 address matches the Target protocol address answers, and it answers directly to the requester's unicast MAC address.

The sender address fields are meaningful even in the request. As RFC 826 specifies, every device that sees the request can record the sender's IP-to-MAC mapping before checking whether it is the target. This optimization works because communication is usually two-way, so a device that just received a request will probably need to reply soon.

The cache check with `arp -a` confirms the practical result: Wireshark's decoded answer and the operating system's cache should agree. The cache entry is temporary, which is why clearing it produced a fresh exchange, and why a machine that changes its network card eventually gets corrected.

> [!note]+ Security connection
>
> ARP has no authentication, so any device can claim an IP address in a reply. Defensive tools such as Dynamic ARP Inspection validate replies against trusted bindings. You can read about that in [[ARP]]; this lab stays observational and does not reproduce attacks. See the Network Security domain for the wider defensive context.

## Learning Outcomes

- [ ] Cleared and inspected the ARP cache on your own machine.
- [ ] Captured a clean ARP request/reply pair with a BPF capture filter.
- [ ] Interpreted the opcode, sender fields, and target fields.
- [ ] Explained why the request is broadcast and the reply is unicast.
- [ ] Verified that the reply updated the local ARP cache.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — the original ARP specification, including the merge step and field layout.
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227) — gratuitous ARP and duplicate address detection.
- [Wireshark Wiki: ARP](https://wiki.wireshark.org/ARP) — display filters and example captures.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — capture filters and packet inspection.
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) — host requirements for address resolution.
