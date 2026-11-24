---
title: ARP Analysis in Wireshark
aliases:
  - Wireshark ARP Analysis
  - Analysing Address Resolution Protocol Traffic
tags:
  - wireshark
  - tools
  - arp
  - network
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ARP Analysis in Wireshark

> [!info]+ Key idea
>
> Wireshark decodes every Address Resolution Protocol field, including `arp.opcode`, `arp.src.proto_ipv4`, and `arp.dst.proto_ipv4`. Those fields let you follow a request and reply pair, spot unsolicited announcements, and detect the conflicting address mappings that reveal ARP spoofing in a lab.

## Introduction

The Address Resolution Protocol maps an IPv4 address to a hardware (MAC) address on a local network. For the protocol theory, see `01-Networking-Fundamentals/Protocols/ARP.md` in the networking fundamentals domain. This note focuses on Wireshark's decoding, filters, and analysis of ARP traffic.

ARP is a layer-two protocol and appears directly in Ethernet frames with EtherType `0x0806`. It is not routed beyond the local broadcast domain, so a capture on the right interface sees all ARP traffic on that segment. This makes ARP especially useful for learning how hosts discover each other.

> [!warning]+ Authorized use only
>
> Capture ARP only on a lab network you own, such as a host-only adapter on `192.168.56.0/24`, or use prepared captures. Never spoof addresses on a network you do not control.

## ARP Fields in Wireshark

An ARP packet contains a fixed header followed by address fields. Wireshark exposes them as follows.

| Field | Meaning |
|---|---|
| `arp.hw.type` | Hardware type, normally 1 for Ethernet |
| `arp.proto.type` | Protocol type, normally `0x0800` for IPv4 |
| `arp.hw.size` | Length of a hardware address, normally 6 |
| `arp.proto.size` | Length of a protocol address, normally 4 |
| `arp.opcode` | 1 for request, 2 for reply, 3 for reverse request, 4 for reverse reply |
| `arp.src.hw_mac` | Sender hardware address |
| `arp.src.proto_ipv4` | Sender protocol address |
| `arp.dst.hw_mac` | Target hardware address, zero in a request |
| `arp.dst.proto_ipv4` | Target protocol address |

Some builds use abbreviations such as `arp.src.hw_mac` and `arp.src.proto_ipv4`; check the Display Filter Reference or right-click a field to insert its exact name. The meanings are unchanged.

In a request, the sender fills in its own MAC and IP addresses and the IP address it wants to resolve. The target MAC field is filled with zeroes because it is unknown. The frame is sent to the broadcast MAC address `ff:ff:ff:ff:ff:ff`.

In a reply, the sender fills in its own addresses and the target address learned from the request. The frame is unicast to the requester's MAC.

```mermaid
flowchart TD
    A["Host wants MAC for 192.168.56.1"] --> B["Broadcast ARP request"]
    B --> C["Owner replies with its MAC"]
    C --> D["Requester stores mapping in ARP cache"]
    B --> E["All hosts on the segment see the request"]
```

## Filters That Answer Real Questions

`arp` selects all ARP frames. It is the starting point for any ARP investigation.

`arp.opcode == 1` selects ARP requests. These are broadcasts asking who owns an address.

`arp.opcode == 2` selects ARP replies. These are unicast answers.

`arp.src.proto_ipv4 == 192.168.56.10` selects frames where the sender claims that IP address. This is the key filter for detecting a conflicting claim.

`arp.dst.proto_ipv4 == 192.168.56.1` selects requests or replies asking about or answering for that address.

`arp.dst.hw_mac == 00:00:00:00:00:00` selects ARP requests with an empty target hardware field, which is normal for a request.

`eth.dst == ff:ff:ff:ff:ff:ff and arp` selects ARP broadcasts, which should be requests or gratuitous announcements.

`arp` combined with `not arp.opcode == 1` leaves replies and other ARP messages, useful when checking for unsolicited answers.

```bash
# All ARP frames in a prepared capture
tshark -r lab-arp.pcapng -Y "arp"

# Requests with sender and target addresses
tshark -r lab-arp.pcapng -Y "arp.opcode == 1" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e arp.src.proto_ipv4 -e arp.src.hw_mac \
  -e arp.dst.proto_ipv4

# Replies with sender and target addresses
tshark -r lab-arp.pcapng -Y "arp.opcode == 2" \
  -T fields -e frame.number -e arp.src.proto_ipv4 -e arp.src.hw_mac

# Frames claiming a specific lab address
tshark -r lab-arp.pcapng -Y "arp.src.proto_ipv4 == 192.168.56.10"
```

## Gratuitous ARP

A gratuitous ARP is a reply sent without a preceding request, usually broadcast, in which a host announces its own address mapping. It is used legitimately when an interface initialises, when a virtual IP address moves between hosts, or when a host detects a duplicate address.

In Wireshark it appears as `arp.opcode == 2` with a broadcast destination and the sender and target protocol addresses equal. It is not an error by itself, but an unexpected announcement deserves investigation.

## Detecting ARP Spoofing in a Lab

ARP has no authentication. Any host on the segment can send a reply claiming that an IP address belongs to its own MAC. This is the basis of ARP spoofing, also called ARP poisoning, which can redirect local traffic through an attacker-controlled machine.

In a prepared capture, the evidence to look for is:

- One IP address mapped to two different MAC addresses in replies.
- Replies arriving when no matching request was sent.
- A MAC address claiming many IP addresses in quick succession.
- Repeated unsolicited replies that keep overriding an existing mapping.

The simple workflow is to filter `arp.opcode == 2`, then group replies by `arp.src.proto_ipv4` and compare `arp.src.hw_mac`. A change in MAC for the same IP is the signal.

> [!note]+ Detection and remediation
>
> Detection in a lab means identifying these patterns in a capture you are authorized to analyse. Remediation on systems you own includes dynamic ARP inspection on switches, static mappings for critical hosts, and segmentation. Do not perform spoofing on any network without explicit authorization.

## Prepared PCAP Exercise

Use a prepared capture named `lab-arp.pcapng`, or generate a clean baseline in a lab.

1. On a host-only lab network, ping a second lab host by IP address to trigger a normal request and reply.
2. Capture with `tshark -i enp0s8 -f "arp" -a duration:15 -w lab-arp.pcapng`.
3. Open the file and apply `arp.opcode == 1`. Find the request and read `arp.src.proto_ipv4`, `arp.src.hw_mac`, and `arp.dst.proto_ipv4`.
4. Apply `arp.opcode == 2`. Confirm that the target MAC in the reply matches the requester's MAC.
5. Apply `arp.src.proto_ipv4 == 192.168.56.10` and list every distinct sender MAC seen for that address. A clean baseline should show one.
6. Open the prepared capture that includes conflicting claims. Repeat step 5 and note the second MAC address.
7. Run the TShark commands above and compare frame numbers with the GUI.

```mermaid
flowchart TD
    A["Clean ARP exchange"] --> B["One IP mapped to one MAC"]
    C["Prepared capture with conflicting claims"] --> D["Same IP mapped to two MACs"]
    D --> E["Filter arp.opcode == 2"]
    E --> F["Group replies by sender IP"]
    F --> G["Identify the unexpected MAC"]
```

## Automation with Python

A script can group ARP replies by claimed IP address and list the MAC addresses seen for each.

```python
"""Group ARP replies by claimed IP address from TShark JSON output."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-arp.pcapng",
    "-Y", "arp.opcode == 2", "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

claims = {}
for packet in packets:
    arp = packet["_source"]["layers"].get("arp", {})
    address = arp.get("arp.src.proto_ipv4")
    mac = arp.get("arp.src.hw_mac")
    if address and mac:
        claims.setdefault(address, set()).add(mac)

for address, macs in sorted(claims.items()):
    print(f"{address} claimed by {len(macs)} MAC address(es)")
    for mac in sorted(macs):
        print(f"  {mac}")
```

Using a set prevents duplicate replies from inflating the count. If an address maps to more than one MAC, the script reports it clearly.

A second script emits CSV for a spreadsheet or a reporting pipeline.

```python
"""Export ARP replies as CSV using TShark field output."""
import subprocess

command = [
    "tshark", "-r", "lab-arp.pcapng",
    "-Y", "arp.opcode == 2",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "arp.src.proto_ipv4",
    "-e", "arp.src.hw_mac", "-e", "arp.dst.proto_ipv4",
    "-e", "arp.dst.hw_mac",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
print(result.stdout)
```

`-E quote=d` may be added if any field could contain a comma. ARP fields do not, so the default is fine here.

## Common Errors

If ARP frames do not appear, confirm that the capture is on the correct segment. ARP does not cross a router, so a capture on loopback will not show traffic between two external lab VMs.

If a target MAC appears as zeroes in a reply, the packet is malformed or crafted. Check [[Packet-Bytes]] to confirm.

If the field name from a tutorial does not work, right-click the field in the Packet Details pane and choose Prepare as Filter to see the abbreviation used by your version.

If you see many ARP requests with no replies, check whether the target host is running and whether a firewall or switch configuration is blocking the response.

## Performance Notes

ARP traffic is small and easy to dissect. On a large capture, apply `arp` before extracting fields. For continuous monitoring, a dedicated detection system is more appropriate than Wireshark, but the same field logic applies.

## Summary

Wireshark decodes ARP opcodes and all address fields, making it straightforward to follow a request and reply pair. Filter with `arp.opcode`, group replies by claimed IP address, and investigate conflicts or unsolicited announcements. Keep all spoofing demonstrations inside an authorized lab and pair detection with remediation.

## Worked Example: Reading One Exchange Field by Field

Open a prepared capture containing a single ARP request and reply. Select the request. The Ethernet frame has a destination of `ff:ff:ff:ff:ff:ff`, confirming that it is a broadcast, and an EtherType of `0x0806`, which selects the ARP dissector.

In the ARP node, the hardware type is 1 and the protocol type is `0x0800`, meaning Ethernet and IPv4. The hardware size is 6 and the protocol size is 4. The opcode is 1, so this is a request. The sender hardware address is the requester's MAC and the sender protocol address is its IP. The target hardware address is all zeroes because it is unknown; the target protocol address is the address being resolved.

Now select the reply. Its opcode is 2. The sender hardware address is the MAC that owns the target IP, and the sender protocol address equals the target protocol address from the request. The target hardware and protocol addresses now describe the original requester. The Ethernet frame is unicast to the requester's MAC rather than broadcast.

The two packets can be tied together by comparing the target protocol address in the request with the sender protocol address in the reply. Wireshark does not add a generated reference for ARP the way it does for DNS, so this comparison is manual. In a script, group requests and replies by that address and compare the sender MAC values, as shown earlier.

## Advanced ARP Topics

Proxy ARP occurs when a router answers an ARP request for an address that belongs to another network. The reply contains the router's MAC address rather than the target host's. This is legitimate in some designs but can be surprising in a lab. The evidence is a reply whose sender MAC does not correspond to the owner of the address you expected.

Gratuitous ARP uses a reply with no preceding request, usually broadcast, where the sender and target protocol addresses are the same. Hosts use it to announce a new mapping, to detect a duplicate address, or to update neighbours after a virtual IP moves. In a capture it appears as unsolicited traffic and should not be treated as an attack without context.

Duplicate address detection generates a short burst of ARP requests for a host's own address before it configures the interface. Seeing such requests from a lab VM during boot is normal.

ARP has no concept of a network beyond the local link, so a capture on one segment cannot show resolution for remote addresses. When a host sends traffic to an address outside its subnet, it ARPs for its default gateway instead. This explains why a capture of Internet-bound traffic still contains ARP requests for the router's lab address.

The Ethernet header and the ARP message both carry MAC addresses. In a normal request they agree for the sender. A crafted packet can make them disagree, which is worth checking in [[Packet-Bytes]] when investigating suspicious traffic.

## Common Mistakes

A common error is to look for ARP on a capture taken on the loopback interface. Local traffic to `127.0.0.1` never uses Ethernet or ARP. Use a host-only adapter when studying resolution.

Another mistake is interpreting every unsolicited reply as spoofing. Gratuitous ARP is legitimate. Check whether the announcement is associated with interface initialisation or a virtual address before calling it suspicious.

A third mistake is assuming that one IP address always maps to one MAC for the whole capture. DHCP can change a lab host's address, and a virtual address can move between machines. Compare timestamps and use transaction context before flagging a change.

Finally, remember that Wireshark field abbreviations differ between versions. Right-click a field and choose Prepare as Filter when a tutorial's name does not work, as described in [[Packet-Details]].

## Further Practice

Use the prepared capture `lab-arp.pcapng` for all three exercises.

1. Count requests and replies separately with `tshark -n -r lab-arp.pcapng -Y "arp.opcode == 1" -T fields -e frame.number` and the equivalent for opcode 2. Explain why the counts need not be equal when a host announces itself gratuitously.
2. Build a table of sender IP and sender MAC from every reply using the JSON pattern from [[Wireshark-Automation]]. Flag any IP address with more than one MAC.
3. Open one request in the GUI, click `arp.dst.hw_mac`, and confirm that the highlighted bytes are all zero. Then compare with a reply where the same field contains the requester's MAC.

Record the display filter used for each exercise. A number without its filter is not reproducible.

## Version and Compatibility Notes

The ARP dissector has been stable for many years, so field names rarely change. The main compatibility issue is the link-layer type: a capture made on a Linux cooked interface has a different pseudo-header before the ARP message, and the Ethernet field names will not apply. Use `capinfos` to check the link type as described in [[PCAP-File-Formats]].

Some builds expose the sender address fields as `arp.src.hw_mac` and `arp.src.proto_ipv4`, while older tutorials may use `arp.src_pa` or similar abbreviations. Right-click a field in the tree and choose Prepare as Filter to see the correct name for your version, or query `tshark -G fields,arp`.

Name resolution affects the display of IP addresses but not the ARP fields themselves. Disable it with `-n` when comparing results across tools.

## Quick Reference

| Question | Display filter |
|---|---|
| Show all ARP frames | `arp` |
| Show only requests | `arp.opcode == 1` |
| Show only replies | `arp.opcode == 2` |
| Find frames claiming one IP | `arp.src.proto_ipv4 == 192.168.56.10` |
| Find ARP broadcasts | `eth.dst == ff:ff:ff:ff:ff:ff and arp` |

For a quick command-line check, run `tshark -n -r lab-arp.pcapng -Y "arp.opcode == 2" -T fields -e arp.src.proto_ipv4 -e arp.src.hw_mac`. Group the output by the first column to reveal conflicting claims. Remember that ARP never crosses a router, so a capture must be on the local segment to see it.

## References

- [Wireshark User's Guide, Protocol Dissection and Display Filters](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, ARP](https://www.wireshark.org/docs/dfref/a/arp.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 826, An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-25.
- [Wireshark CaptureFilters wiki](https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
