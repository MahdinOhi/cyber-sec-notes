---
title: Protocol Filters in tcpdump
aliases:
  - tcpdump Protocol Primitives
  - Filtering by Protocol
  - ip proto in tcpdump
tags:
  - linux
  - tcpdump
  - bpf
  - filters
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Protocol Filters in tcpdump

> [!info]+ Key idea
>
> Protocol primitives select packets by the protocol field at a chosen layer. Simple keywords such as `ip`, `arp`, `tcp`, and `icmp` cover common cases, while `ip proto` and `ip6 proto` accept a protocol number or name for anything else. Encapsulation keywords such as `vlan` and `mpls` both match a tag and shift the decoding offsets for everything that follows.

## The common protocol primitives

The shortest protocol filters are single keywords. `ip` selects IPv4 packets, `ip6` selects IPv6 packets, `arp` and `rarp` select address resolution packets, `tcp`, `udp`, and `sctp` select those transport protocols, and `icmp` and `icmp6` select Internet Control Message Protocol packets for IPv4 and IPv6 respectively.

```bash
# IPv4 only
sudo tcpdump -i eth1 -n -- 'ip'

# ICMP echo requests and replies, useful for connectivity tests
sudo tcpdump -i eth1 -n -- 'icmp'

# ARP traffic, useful for studying address resolution
sudo tcpdump -i eth1 -n -- 'arp'

# Transport protocols
sudo tcpdump -i eth1 -n -- 'tcp or udp or sctp'
```

No special privilege is needed to compile these; live capture needs root or CAP_NET_RAW. The output is the normal description, and verification is to generate known traffic of that protocol and confirm it appears. For example, a ping generates ICMP, an ARP request is generated when a host resolves a neighbouring address, and a web request generates TCP.

One subtlety: `tcp` as a protocol primitive matches IPv4 or IPv6 packets carrying TCP, while `ether proto \ip` would match the EtherType at layer two. The unqualified keyword is usually what you want.

## How protocol keywords expand

The manual describes several abbreviations that are useful to know because they explain what a keyword really tests. `icmp` is an abbreviation for `ip proto 1`. `igmp` is `ip proto 2`. `carp` and `vrrp` are `ip proto 112`. `icmp6` is `ip6 proto 58`. The transport keywords `tcp`, `udp`, `sctp`, `ah`, `esp`, and `pim` are abbreviations for `proto \name`, meaning IPv4 or IPv6 with that protocol number.

```bash
# These are equivalent
sudo tcpdump -n -- 'icmp'
sudo tcpdump -n -- 'ip proto 1'

# These are equivalent
sudo tcpdump -n -- 'tcp'
sudo tcpdump -n -- 'proto \tcp'
```

The backslash escapes a name that is also a language keyword. Without it, the parser may interpret the word as a primitive rather than a protocol value. This is a common source of syntax errors when moving from keywords to numeric protocol filters.

The link-layer abbreviations follow the same pattern. `ip`, `ip6`, `arp`, `rarp`, `atalk`, `aarp`, `decnet`, `iso`, `stp`, `ipx`, and `netbeui` are abbreviations for `ether proto \protocol`, meaning they test the EtherType field of an Ethernet frame.

## The ip proto and ip6 proto primitives

For protocols without a convenient keyword, use `ip proto protocol` or `ip6 proto protocol`. The value may be a number or a name recognised by the system protocol database, typically read from `/etc/protocols`. Examples include `ah`, `esp`, `eigrp`, `icmp`, `igmp`, `pim`, `sctp`, `tcp`, `udp`, and `vrrp`.

```bash
# OSPF uses IP protocol number 89
sudo tcpdump -i eth1 -n -- 'ip proto 89'

# ESP, used by IPsec
sudo tcpdump -i eth1 -n -- 'ip proto esp'

# Gre, protocol 47
sudo tcpdump -i eth1 -n -- 'ip proto 47'
```

The manual notes that most of these protocol names are also keywords and must be escaped when used as values in the generic `proto` primitive. In `ip proto esp`, the context makes the meaning clear, but `proto \esp` is the safe general form.

A critical limitation is that these primitives do not chase the protocol header chain. If an IPv6 packet contains an extension header before the protocol of interest, `ip6 proto` may not see through it. The solution is `protochain`, discussed shortly.

## The protochain primitives

`ip protochain protocol`, `ip6 protochain protocol`, and the family-independent `protochain protocol` match packets that contain the given protocol anywhere in the protocol header chain. For example, `ip6 protochain 6` matches an IPv6 packet whose chain includes a TCP header, even if an authentication, routing, or hop-by-hop header appears between the IPv6 header and the TCP header.

```bash
# TCP hidden behind IPv6 extension headers
sudo tcpdump -i eth1 -n -- 'ip6 protochain 6'

# IPv4 equivalent
sudo tcpdump -i eth1 -n -- 'ip protochain 6'
```

> [!warning]+ protochain is expensive
>
> The manual explicitly warns that the BPF code for protochain is complex, cannot be optimized by the BPF optimizer, and may not be supported by kernel filter engines. This means more packets may be dropped. Use it only when the simple protocol primitives fail to match packets you know are present, and increase the buffer with `-B` when you do.

## EtherType filtering

The `ether proto protocol` primitive tests the EtherType field of an Ethernet frame. The value may be a number or one of several names such as `arp`, `ip`, `ip6`, `rarp`, `lldp`, `stp`, `slow`, `atalk`, `ipx`, and `decnet`.

```bash
# Link-layer discovery frames
sudo tcpdump -i eth1 -n -- 'ether proto 0x88cc'

# Spanning tree frames
sudo tcpdump -i eth1 -n -- 'ether proto stp'

# IPv4 at the link layer
sudo tcpdump -i eth1 -n -- 'ether proto \ip'
```

For Ethernet, most of these tests inspect the EtherType field. Exceptions include `iso`, `stp`, and `netbeui`, which check for an 802.3 frame and then examine the LLC header. For FDDI, Token Ring, and 802.11, the protocol identification usually comes from an LLC header in SNAP format. These details matter when working with unusual link types, but ordinary Ethernet labs use the simple EtherType path.

## VLAN and MPLS primitives

`vlan [vlan_id]` matches an IEEE 802.1Q VLAN frame and optionally a specific VLAN identifier. Using `vlan` changes the decoding offsets for the rest of the expression, because later fields are shifted by the four-byte VLAN tag. The keyword may appear more than once to navigate nested VLAN hierarchies.

```bash
# Any VLAN-tagged frame
sudo tcpdump -i eth1 -n -- 'vlan'

# VLAN 100 specifically
sudo tcpdump -i eth1 -n -- 'vlan 100'

# IPv4 inside VLAN 100
sudo tcpdump -i eth1 -n -- 'vlan 100 and ip'

# VLAN 200 nested inside VLAN 100
sudo tcpdump -i eth1 -n -- 'vlan 100 and vlan 200'
```

`mpls [label_num]` behaves similarly for MPLS labels. Each use shifts offsets by four bytes, so nested labels can be examined in order.

```bash
# Any MPLS packet
sudo tcpdump -i eth1 -n -- 'mpls'

# Outer label 100000 and inner label 1024
sudo tcpdump -i eth1 -n -- 'mpls 100000 and mpls 1024'

# IPv4 host behind an inner label
sudo tcpdump -i eth1 -n -- 'mpls and mpls 1024 and host 192.9.200.1'
```

Tunnel keywords such as `geneve [vni]` and `vxlan [vni]` also shift offsets, allowing filters such as `vxlan 0x7 and ip6` to examine IPv6 inside a VXLAN tunnel. This is advanced but increasingly relevant in virtualised lab networks.

## Wireless protocol primitives

On IEEE 802.11 interfaces, especially in monitor mode, a set of wireless primitives becomes available. `wlan type mgt`, `wlan type ctl`, and `wlan type data` match management, control, and data frames. Subtypes include `beacon`, `probe-req`, `probe-resp`, `auth`, and `deauth` for management frames, and `ack`, `rts`, and `cts` for control frames. Address primitives `wlan ra`, `wlan ta`, and `wlan addr1` through `wlan addr4` match particular address fields.

```bash
# Beacon frames from nearby access points
sudo tcpdump -I -i wlan0 -n -- 'wlan type mgt subtype beacon'

# Deauthentication frames, useful for studying a wireless lab
sudo tcpdump -I -i wlan0 -n -- 'wlan type mgt subtype deauth'
```

These filters require monitor mode and a driver that supports it. Only use them against an access point you own or a prepared capture. See Interface-Selection for the `-I` option and its effect on link-layer types.

## A decision guide for choosing a protocol filter

The number of options can feel overwhelming. A simple decision process helps. Decide which layer identifies the traffic. If it is an application carried by TCP or UDP, use `tcp` or `udp` plus a port. If it is a network-layer protocol with a keyword, use that keyword. If it has no keyword, use `ip proto` or `ip6 proto`. If extension headers may hide it, use `protochain`. If it is encapsulated, start with the encapsulation keyword so the offsets are correct.

```mermaid
flowchart TD
    A["What identifies the traffic"] --> B{"Common keyword exists"}
    B -->|Yes| C["Use ip arp tcp udp icmp and friends"]
    B -->|No| D{"Encapsulated"}
    D -->|Yes| E["Start with vlan mpls or vxlan keyword"]
    D -->|No| F{"Extension headers possible"}
    F -->|Yes| G["Use protochain"]
    F -->|No| H["Use ip proto or ip6 proto with a number"]
```

## Troubleshooting protocol filters

An empty capture often means an encapsulation offset issue. If you filter for `ip` inside a VLAN but omit `vlan`, the IP header is not where the filter expects it, so nothing matches. Add the encapsulation keyword first. If you filter for a transport protocol behind IPv6 extension headers, switch to `protochain`.

A syntax error frequently comes from an unescaped keyword. If `proto tcp` fails, try `proto \tcp`. If a protocol name is not recognised, check `/etc/protocols` on the local system or use the numeric value. Remember that protocol name availability varies between operating systems, which is why numbers are more portable.

Unexpected packets usually come from the implicit protocol set. `ip` captures all IPv4 traffic, including TCP, UDP, and ICMP. Combine it with a port or host to narrow the result.

Always compile with `-d` before a long capture and test with a short `-c` run.

```bash
# Compile before capturing
tcpdump -d -i eth1 -- 'vlan 100 and ip and tcp port 443'

# Verify with a short run
sudo tcpdump -i eth1 -n -c 10 -- 'vlan 100 and ip and tcp port 443'
```

## Security considerations

Protocol filters are a common source of blind spots in detection. A rule that watches only `ip proto 6` for TCP will not see TCP inside a tunnel unless encapsulation keywords are used. An analyst who assumes otherwise may conclude there is no TCP activity when there is plenty hidden in VXLAN or MPLS. Understanding offset-shifting keywords is therefore a defensive skill as well as a capture skill.

On wireless networks, management frame filters reveal deauthentication and disassociation frames, which are central to certain attacks. Capturing them is legitimate only on an owned access point or a prepared capture, and any demonstration should be paired with remediation such as enabling protected management frames where supported.

## Automation example

A Python helper can take a protocol expression, compile it for verification, and run a bounded capture, storing the compiled program for evidence.

```python
import subprocess
import sys
import datetime

expression = " ".join(sys.argv[1:])
if not expression:
    raise SystemExit("usage: capture-proto.py <filter expression>")

compiled = subprocess.run(["tcpdump", "-d", "-i", "eth1", "--", expression],
                          capture_output=True, text=True, check=True)
print(compiled.stdout)
out = "proto-" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S") + ".pcap"
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-c", "100",
                "-w", out, "--", expression], check=True)
```

Joining command-line arguments into one expression string is convenient, but callers must quote shells correctly. In a controlled lab script, a fixed expression inside the file is safer than accepting arbitrary input.

## Summary

Use single-keyword protocol filters for common cases, `ip proto` and `ip6 proto` for other protocols, and `protochain` when extension headers are involved. Encapsulation keywords such as `vlan`, `mpls`, and `vxlan` shift decoding offsets and must come before the inner protocol test. Escape protocol names that are also keywords, and verify every filter with `-d`.

## Protocol numbers worth knowing

When no keyword exists, a numeric protocol value is portable across systems because the assignments are standard. The following values appear often in lab work.

| Number | Protocol | Common reason to filter |
|---|---|---|
| 1 | ICMP | Connectivity and error messages |
| 2 | IGMP | Multicast group management |
| 6 | TCP | Most application traffic |
| 17 | UDP | DNS, DHCP, NTP, streaming |
| 41 | IPv6 in IPv4 | Tunnel traffic |
| 47 | GRE | Generic encapsulation |
| 58 | ICMPv6 | IPv6 control messages |
| 89 | OSPF | Routing protocol |
| 112 | VRRP or CARP | Router redundancy |
| 132 | SCTP | Telephony signalling |

```bash
# OSPF routing updates
sudo tcpdump -i eth1 -n -- 'ip proto 89'

# GRE tunnels
sudo tcpdump -i eth1 -n -- 'ip proto 47'
```

The names accepted by `ip proto` come from the system protocol database, which is usually `/etc/protocols`. Availability varies between operating systems, so a name that works on one machine may fail on another. Numeric values avoid this portability problem.

## Encapsulation in modern networks

Encapsulation is the norm rather than the exception in virtualised and cloud lab environments. A packet may be wrapped in VLAN, then VXLAN, then carried over UDP, before the inner IP header appears. A filter written as though the packet were plain Ethernet will silently fail.

The order of keywords must follow the order of encapsulation. Start with the outermost tag and work inward.

```bash
# IPv4 inside VXLAN inside UDP
sudo tcpdump -i eth1 -n -- 'udp port 4789 and vxlan and ip'

# IPv6 inside a VLAN tag
sudo tcpdump -i eth1 -n -- 'vlan 100 and ip6'
```

The manual notes that `vxlan [vni]` and `geneve [vni]` shift decoding offsets just like `vlan` and `mpls`. Once the keyword appears, later primitives examine the inner headers. This is why the order matters: writing `ip` before `vxlan` asks tcpdump to look at the outer header, which is UDP rather than IP.

Verification is essential. Compile the filter with `-d`, then run a short capture while generating traffic that you know crosses the tunnel. If nothing appears, inspect the file with `-e` and `-v` to see the actual header stack, then adjust the keyword order.

## Protocol filters and false assumptions

A protocol filter identifies a header, not an application. `tcp port 80` does not guarantee HTTP, and `udp port 53` does not guarantee DNS. The `-T` option can force an interpretation when a protocol runs on a non-standard port, but it cannot make arbitrary data into a valid protocol decode.

A related assumption concerns encryption. A `tcp port 443` filter shows the TLS connection, but the payload is encrypted. The filter tells you that a conversation happened; it does not tell you what was said. This limitation is important in security analysis, where a lack of visible content is not evidence of a lack of activity.

## References

- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [protocols(5) manual page](https://man7.org/linux/man-pages/man5/protocols.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [IEEE 802.1Q VLAN documentation](https://www.kernel.org/doc/Documentation/networking/vlan.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
