---
title: Network Filters in tcpdump
aliases:
  - tcpdump net Primitive
  - CIDR Filters in tcpdump
  - Subnet Capture Filters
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

# Network Filters in tcpdump

> [!info]+ Key idea
>
> The `net` primitive matches packets whose source or destination address belongs to a network prefix. The safest modern form is CIDR notation such as `192.168.56.0/24`; older shorthand forms infer a mask from how many octets you write, and the `net mask` form supports arbitrary masks. Direction and protocol qualifiers narrow the match just as they do for hosts.

## The basic net primitive

The `net` primitive is true when the source or destination address belongs to the specified network. Unlike `host`, the `net` keyword remains mandatory even when a direction qualifier is present: `src net 192.168.56.0/24`, not `src 192.168.56.0/24`.

```bash
# Traffic to or from the lab subnet
sudo tcpdump -i eth1 -n -- 'net 192.168.56.0/24'

# Only traffic entering the subnet
sudo tcpdump -i eth1 -n -- 'dst net 192.168.56.0/24'

# Restrict to IPv4
sudo tcpdump -i eth1 -n -- 'ip net 192.168.56.0/24'
```

The effect is a prefix match rather than an exact address match. No special privilege is needed to compile the filter; a live capture needs root or CAP_NET_RAW. Expected output is the normal packet lines. Verification is to generate traffic to two addresses, one inside and one outside the prefix, and confirm that only the inside address matches.

## Address notations and implied masks

The manual describes several ways to write an IPv4 network number. The notation determines the implied netmask.

A dotted quad such as `192.168.1.0` implies a /32 mask in the `net` primitive, which makes it effectively a host match. A dotted triple such as `192.168.1` implies /24. A dotted pair such as `172.16` implies /16. A single number such as `10` implies /8.

```bash
# Equivalent forms for a /24 network
sudo tcpdump -n -- 'net 192.168.1.0/24'
sudo tcpdump -n -- 'net 192.168.1'

# Equivalent forms for a /16 network
sudo tcpdump -n -- 'net 172.16.0.0/16'
sudo tcpdump -n -- 'net 172.16'
```

> [!warning]+ A dotted quad in net is a host match
>
> Writing `net 192.168.1.5` implies /32 and matches only that single address. Students often expect a /24 and are confused by the narrow result. If you mean a subnet, write the CIDR suffix explicitly. This is the single most common mistake with network filters.

IPv6 network numbers written without a prefix length are treated as /128, which is again a host match. For a genuine IPv6 prefix you must use CIDR notation such as `2001:db8::/32`.

```bash
# IPv6 host, because the implied mask is /128
sudo tcpdump -n -- 'net 2001:db8::1'

# A genuine IPv6 prefix match
sudo tcpdump -n -- 'net 2001:db8::/32'
```

## The CIDR form

The form `net netaddr/len` is the recommended way to express a prefix. For IPv4, `len` is an integer from 0 to 32. For IPv6, it is from 0 to 128. A length equal to the maximum is a host match, and a length of zero matches any address, which effectively reduces the primitive to a protocol match.

```bash
# A host-only routing lab prefix
sudo tcpdump -i eth1 -n -- 'net 192.168.56.0/24'

# A private range
sudo tcpdump -i eth1 -n -- 'net 10.0.0.0/8'

# A single address expressed as CIDR
sudo tcpdump -i eth1 -n -- 'net 192.168.56.10/32'
```

Because the CIDR form states the mask explicitly, it is portable and readable. Use it in every note and script unless there is a specific reason to do otherwise.

## The net mask form

The older form `net netaddr mask netmask` matches addresses in a network with an explicitly written dotted mask. It supports IPv4 only in the current libpcap implementation. Both the network address and the mask use IPv4 network notation, except that the single-number shorthand is not allowed.

```bash
# Equivalent to net 192.168.0.0/16
sudo tcpdump -n -- 'net 192.168 mask 255.255'

# Fully written mask
sudo tcpdump -n -- 'net 192.168.0.0 mask 255.255.0.0'
```

The manual points out that the mask can be any 32-bit value, not necessarily one of the 33 legal CIDR prefix lengths. That flexibility is mostly historical; arbitrary masks that are not contiguous are rarely meaningful. For normal work, CIDR is clearer and less error-prone.

> [!note]+ Direction qualifier stays mandatory here too
>
> With both the `net mask` and CIDR forms, using a direction qualifier still requires the word `net`. Write `src net 192.168.0.0/16`, not `src 192.168.0.0/16`.

## Protocol qualifiers on network filters

A net primitive may be qualified with `arp`, `ip`, `ip6`, or `rarp`. This matters because an unqualified net filter matches all of those families. If you only care about IPv4 conversations, add `ip` to avoid ARP noise.

```bash
# Includes ARP and RARP as well as IP
sudo tcpdump -n -- 'net 192.168.56.0/24'

# IPv4 only, cleaner output for most labs
sudo tcpdump -n -- 'ip net 192.168.56.0/24'

# IPv6 only
sudo tcpdump -n -- 'ip6 net 2001:db8::/32'
```

## Broadcast and multicast primitives

Broadcast and multicast are related to networks but are separate primitives. `ether broadcast` matches a link-layer broadcast destination such as FF:FF:FF:FF:FF:FF, and the `ether` keyword is optional. `ether multicast` matches a link-layer multicast destination, which for Ethernet can be detected by the low bit of the first byte being set.

For IPv4, `ip broadcast` is more subtle than it appears. It matches packets whose destination has a host part of all ones or all zeros, and it requires the capture caller to supply a netmask. tcpdump obtains that from the interface. The manual warns that the primitive ignores the network part and can therefore match far more packets than expected, especially on an interface with multiple IPv4 addresses and different masks. The recommended alternative when precision matters is to name the exact addresses.

```bash
# Link-layer broadcast and multicast
sudo tcpdump -n -- 'broadcast or multicast'

# IPv4 multicast traffic
sudo tcpdump -n -- 'ip multicast'

# IPv6 multicast traffic
sudo tcpdump -n -- 'ip6 multicast'

# Precise alternative to a broad ip broadcast match
sudo tcpdump -n -- 'ip dst host 192.168.56.255'
```

The distinction between `broadcast` and `ip broadcast` is worth remembering. The first checks the Ethernet destination; the second examines the IPv4 destination using a netmask. On a normal Ethernet LAN they often select similar packets, but they are not interchangeable.

## Length primitives

Two simple primitives compare packet length. `less length` is true when the packet length is less than or equal to the value. `greater length` is true when it is greater than or equal to the value.

```bash
# Small packets only, useful for looking at control traffic
sudo tcpdump -n -- 'less 64'

# Large packets only, useful for bulk transfer traffic
sudo tcpdump -n -- 'greater 1000'
```

These are equivalent to `len <= length` and `len >= length` in the arithmetic form. They are convenient for quickly separating small acknowledgements from large data packets, though a port or protocol filter is usually more precise.

## How network matching works internally

At the BPF level, a network match loads the appropriate address bytes from the packet, applies a bitwise AND with the mask, and compares the result with the network address. For CIDR /24, the mask is 255.255.255.0, so the last byte is ignored. The comparison is done on both source and destination unless a direction qualifier is present.

```mermaid
flowchart TD
    A["Load source address bytes"] --> B["AND with mask"]
    B --> C{"Equals network address"}
    C -->|Yes| D["Keep packet"]
    C -->|No| E["Load destination address bytes"]
    E --> F["AND with mask"]
    F --> G{"Equals network address"}
    G -->|Yes| D
    G -->|No| H["Discard packet"]
```

Understanding this sequence explains why a /32 net filter behaves exactly like a host filter, and why an over-broad mask matches surprising packets. Compile any network filter with `-d` to see the mask constant that libpcap generated.

## Troubleshooting network filters

An empty capture often means the prefix is wrong. Verify the actual subnet with `ip -4 addr show` on the lab machines rather than assuming an address plan. If a filter uses a dotted quad without a suffix, add `/24` and try again. If a name is used, switch to numeric notation.

Unexpected packets are usually caused by the implicit protocol set or by the `ip broadcast` behaviour. Add `ip` or `ip6` to narrow families, or replace a broadcast primitive with an exact host filter. If ARP packets clutter the result, add `ip`.

Drops at the end of a capture mean the filter is too broad for the traffic rate. Combine the network filter with a host or port filter to reduce volume, or increase the buffer with `-B`.

## Automation example

A script can take a CIDR prefix as input, compile the filter for verification, and capture a bounded number of packets into a timestamped file.

```bash
#!/bin/bash
set -euo pipefail
PREFIX="${1:?usage: capture-net.sh <cidr>}"
IFACE="eth1"
FILTER="ip net ${PREFIX}"
tcpdump -d -i "$IFACE" -- "$FILTER" >/dev/null
sudo tcpdump -i "$IFACE" -n -B 4096 -c 200 -w "net-$(date +%s).pcap" -- "$FILTER"
```

A Python version uses `subprocess` without a shell and prints the compiled program so it can be stored as evidence.

```python
import subprocess
import sys
import datetime

prefix = sys.argv[1]
flt = f"ip net {prefix}"
compiled = subprocess.run(["tcpdump", "-d", "-i", "eth1", "--", flt],
                          capture_output=True, text=True, check=True)
print(compiled.stdout)
out = "net-" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S") + ".pcap"
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-B", "4096",
                "-c", "200", "-w", out, "--", flt], check=True)
```

Both examples are intended for a lab interface and assume appropriate privileges.

## Security considerations

Network filters should be as narrow as the investigation allows. Capturing an entire private range in a shared environment can collect data from many systems and may breach policy even if each system is individually authorized. Use a specific host or port in combination with the network filter when possible. Treat resulting files as sensitive and delete them after analysis.

For defenders, prefix filters appear in many security tools, and the same mask logic applies. A rule written with a dotted triple implies /24, not /32, and that difference can change scope dramatically. Reading such rules with the BPF defaults in mind prevents misinterpretation.

## Summary

Use `net` with explicit CIDR notation for clarity. A dotted quad implies /32, a dotted triple implies /24, a dotted pair implies /16, and a single number implies /8. Direction qualifiers require the `net` keyword, and protocol qualifiers separate IPv4, IPv6, ARP, and RARP. Broadcast and multicast are separate primitives, with `ip broadcast` deserving special caution. Verify with `-d` and controlled traffic.

## Netmask semantics in detail

Network filters depend on bitwise masking, and understanding the operation removes most of the confusion about shorthand forms. An IPv4 address is a 32-bit number. A netmask is a 32-bit number whose one-bits mark the network portion and whose zero-bits mark the host portion. A match occurs when the address and the mask are combined with bitwise AND and the result equals the network address.

For a /24 prefix the mask is 255.255.255.0. Applying it to 192.168.56.10 yields 192.168.56.0, so the address belongs to that network. Applying it to 192.168.57.10 yields 192.168.57.0, which is different, so the address is outside. This is exactly what the BPF program does for every packet.

The shorthand forms work by choosing a mask based on how many octets you write. A dotted pair supplies two octets and implies /16, a dotted triple supplies three and implies /24, and a dotted quad supplies four and implies /32. The single-number form implies /8. Writing the CIDR suffix removes all ambiguity.

```bash
# These three forms select the same /24 network
sudo tcpdump -n -- 'net 192.168.56.0/24'
sudo tcpdump -n -- 'net 192.168.56'
sudo tcpdump -n -- 'net 192.168.56.0 mask 255.255.255.0'
```

A subtle case arises with an interface that has several IPv4 addresses. The `ip broadcast` primitive uses a netmask supplied by the capture caller, and the manual warns that it ignores the network portion of the destination. On a multi-addressed interface this can match addresses far outside the intended network. When precision matters, name the exact broadcast address with `ip dst host` instead.

## Common subnet capture scenarios

Three scenarios account for most uses of network filters in a lab.

The first is confirming that two hosts are on the same logical network. Capture with a /24 filter on one host and generate a ping from the other. If ARP appears and the ping succeeds, the prefix is correct. This is a quick way to validate an address plan before building a larger exercise.

The second is studying routing behaviour. Capture on a host with two interfaces and filter for a remote network prefix. The packets should appear only on the interface that the routing table selects, which you can confirm with `ip route get`.

The third is measuring background traffic. A filter for a private range such as `10.0.0.0/8` gives a broad view of internal activity. Combine it with `--count` for a quick total and with `-q` for a terse list of conversations.

```bash
# Validate a local subnet
sudo tcpdump -i eth1 -n -c 10 -- 'net 192.168.56.0/24'

# Count traffic to a private range
tcpdump --count -r lab.pcap -- 'net 10.0.0.0/8'

# Terse view of conversations
tcpdump -n -r lab.pcap -q -- 'net 192.168.56.0/24'
```

In all cases, compile the filter with `-d` and check the final summary. A broad network filter on a busy link fills the capture buffer quickly, so prefer a host or port filter when the question allows it.

## Combining network filters with length and protocol tests

Network filters describe which addresses are involved, but they say nothing about what the packets carry. Combining them with a protocol and a length test produces a much more specific view.

```bash
# Large IPv4 packets inside the lab subnet
sudo tcpdump -i eth1 -n -- 'ip net 192.168.56.0/24 and greater 1000'

# Small control packets in the same subnet
sudo tcpdump -i eth1 -n -- 'ip net 192.168.56.0/24 and less 100'
```

Large packets often indicate file transfers or bulk data, while small packets dominate acknowledgements and control traffic. This is a coarse but quick way to characterise a subnet before writing more precise filters.

Direction qualifiers combine naturally. `src net 192.168.56.0/24 and dst net 10.0.0.0/8` selects traffic crossing from one prefix to another, which is useful when studying routing or NAT boundaries in a lab.

## References

- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [RFC 4632 Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632) — IETF, August 2006. Accessed 2026-11-25.
- [Linux ip-address(8) manual page](https://man7.org/linux/man-pages/man8/ip-address.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
