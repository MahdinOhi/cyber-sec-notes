---
title: Host Filters in tcpdump
aliases:
  - tcpdump host Primitive
  - Filtering by IP Address
  - tcpdump src and dst Host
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

# Host Filters in tcpdump

> [!info]+ Key idea
>
> The `host` primitive matches packets whose source or destination address equals a given host, and it works across ARP, IPv4, and IPv6 unless you restrict it with a protocol qualifier. Adding `src` or `dst` narrows the direction, while adding `ether` switches the test from the IP address to the link-layer MAC address.

## The basic host primitive

The simplest host filter is `host` followed by an address or name. Its syntax is `host id`, where the type qualifier `host` may be omitted because host is the default type.

```bash
# Match traffic to or from a lab target
sudo tcpdump -i eth1 -n -- 'host 192.168.56.10'

# The same filter with the default type omitted
sudo tcpdump -i eth1 -n -- '192.168.56.10'
```

The effect is to match any packet where either the source or the destination address equals 192.168.56.10. No special privilege is needed to compile the filter, but a live capture needs root or CAP_NET_RAW. Output is the normal packet description. Verification is to generate a ping to the host and confirm that both the echo request and echo reply appear; if only one appears, a direction qualifier or a switching issue is likely involved.

A frequent surprise is that `host` matches both directions. This is the documented default direction `src or dst`. If you only want requests leaving your machine, use `src host`. If you only want replies, use `dst host`.

```bash
# Only packets originating from the host
sudo tcpdump -i eth1 -n -- 'src host 192.168.56.10'

# Only packets addressed to the host
sudo tcpdump -i eth1 -n -- 'dst host 192.168.56.10'

# Both directions stated explicitly
sudo tcpdump -i eth1 -n -- 'src or dst host 192.168.56.10'
```

## Address forms the host primitive accepts

The manual describes several address notations. An IPv4 host number may be a dotted quad such as 192.168.56.10, but libpcap also accepts dotted triples, dotted pairs, and single numbers with the usual shorthand meaning of a network rather than a host. A dotted triple such as 192.168.10 means 192.168.10.0/24, so it is really a network match and belongs conceptually with the Network-Filters note. Single numbers can be written in decimal, octal with a leading zero, or hexadecimal with a 0x prefix.

An IPv6 host number may be written in full form, with zero compression, or as an IPv4-mapped address. The current libpcap tolerates an optional `/128` suffix after an IPv6 host in this primitive, but the manual calls that an implementation quirk that may be removed, so do not rely on it in portable scripts.

```bash
# Dotted quad IPv4
sudo tcpdump -n -- 'host 192.168.56.10'

# Full or compressed IPv6
sudo tcpdump -n -- 'host 2001:db8::1'

# Hexadecimal IPv4 notation, less readable but valid
sudo tcpdump -n -- 'host 0xc0a8380a'
```

The hexadecimal example represents 192.168.56.10. It is valid but poor documentation practice because a reader must decode it. Prefer dotted quads in notes and scripts.

## Names and the effect of -n

A host id may be a name that resolves using the system name resolution mechanisms, typically DNS or the hosts file. If a name resolves to more than one address, the primitive is true as soon as any of the resolved addresses matches the packet.

```bash
# Using a name, subject to name resolution
sudo tcpdump -i eth1 -- 'host lab-target'

# Recommended for predictable captures: numeric output
sudo tcpdump -i eth1 -n -- 'host lab-target'
```

The `-n` option does not prevent the filter name from being resolved; it prevents tcpdump from converting addresses it sees into names when printing. To avoid name resolution in the filter itself, use a numeric address. This distinction matters in an isolated lab with no DNS: a filter using a name will fail to compile or match nothing, while `-n` only changes the printed output.

> [!warning]+ Name resolution can stall a capture
>
> Resolving names can be slow or can hang if a DNS server is unreachable. The `-n` flag speeds up output by skipping reverse lookups, but the safer habit is to write numeric addresses in both the filter and the capture. The `-f` option exists for an old Sun NIS problem and forces foreign IPv4 addresses to print numerically; it is rarely needed today.

## Protocol-qualified host filters

A host primitive may be qualified with a protocol, which limits which address family or header is examined. The valid protocol qualifiers for host are `arp`, `ip`, `ip6`, and `rarp`.

```bash
# Only IPv4 packets involving the host
sudo tcpdump -n -- 'ip host 192.168.56.10'

# Only IPv6 packets involving the host
sudo tcpdump -n -- 'ip6 host 2001:db8::1'

# Only ARP packets involving the host
sudo tcpdump -n -- 'arp host 192.168.56.10'
```

The manual explains the logic precisely. For a name that resolves only to an IPv6 address, `arp host` returns an error but plain `host` is valid and means IPv6. For a name that resolves only to IPv4, `ip6 host` returns an error but plain `host` is valid and means ARP, IPv4, or RARP. For a name that resolves to both families, `ip host` ignores the IPv6 addresses and `ip6 host` ignores the IPv4 addresses. This behaviour is why an unqualified `host` is both convenient and broad.

The relationship between address family and protocol is worth visualising.

```mermaid
flowchart TD
    A["host id"] --> B{"Protocol qualifier"}
    B -->|ip| C["Match IPv4 source or destination"]
    B -->|ip6| D["Match IPv6 source or destination"]
    B -->|arp or rarp| E["Match ARP sender or target address"]
    B -->|none| F["Match any family that makes sense"]
    F --> G["ARP IPv4 RARP and IPv6 as applicable"]
```

## Ethernet host filters

The `ether host` primitive matches a link-layer MAC address rather than an IP address. Its syntax is `ether host ethernameaddr`, where the address may come from the ethers database or be written numerically. The direction qualifier may be added, and when it is, the word `host` becomes optional: `ether src aa:bb:cc:dd:ee:ff` is valid.

```bash
# Match either direction by MAC address
sudo tcpdump -n -- 'ether host 00:11:22:33:44:55'

# Match only frames sourced from that MAC
sudo tcpdump -n -- 'ether src 00:11:22:33:44:55'

# Match only frames destined for that MAC
sudo tcpdump -n -- 'ether dst 00:11:22:33:44:55'
```

Valid MAC formats include colon-separated, dot-separated, and hyphen-separated hexadecimal groups, as well as a continuous twelve-digit form. The manual notes that `aa:00:04:00:1d:04` means the same as `AA-0-4-0-1D-4`, showing that leading zeros in a group are optional.

This primitive is valuable for identifying a specific device regardless of which IP address it uses, such as tracking a lab machine that changes address between reboots. It also reveals ARP traffic that an IP host filter would miss. Verification with `-e` is helpful because that option prints the link-layer addresses on each line, letting you confirm that the filter matches the intended MAC.

## The gateway primitive

The `gateway` primitive is less common but useful for understanding routing. It is true when a packet used the named host as a gateway: the source or destination link-layer address is that of the host, but neither the source nor the destination IP address is that host.

```bash
# Frames sent through a router without being addressed to it at layer 3
sudo tcpdump -n -- 'gateway router.lab'
```

The manual notes strict requirements. The host must be a name and must be found both by the normal host-name-to-IP resolution and by the host-name-to-Ethernet resolution mechanism such as `/etc/ethers`. The primitive is valid only for Ethernet-like link-layer types and cannot be applied to packets encapsulated in MPLS, VXLAN, or Geneve. Because of these constraints it is rarely used in modern labs, and a simpler combination such as `ether host <mac> and not ip host <ip>` expresses the idea more transparently.

## Host filters on the any interface

When capturing on the Linux `any` pseudo-interface, the capture uses a cooked header and is not promiscuous. Host filters still work on the IP addresses, because those are above the link layer. Ethernet host filters do not work meaningfully there, because the real Ethernet header is not present. If you need MAC-level filtering, choose a real interface.

```bash
# Works on any: IP-level host filter
sudo tcpdump -i any -n -- 'host 192.168.56.10'

# Avoid on any: the Ethernet header is cooked away
sudo tcpdump -i any -n -- 'ether host 00:11:22:33:44:55'
```

## Troubleshooting host filters

An empty capture usually has one of a few causes. The address may be wrong, especially if a lab uses DHCP and the target changed address. The direction may be wrong; test by removing `src` or `dst`. The interface may be wrong; confirm with `tcpdump -D`. A name may fail to resolve; switch to a numeric address. The capture may be on a switched network where traffic between two other hosts never reaches your port; use a host-only topology or a span port.

Unexpected extra packets usually come from the broad default. An unqualified `host` matches ARP as well as IP, so you may see ARP requests you were not expecting. Add `ip` or `ip6` to narrow the set. Conversely, a filter with `ip host` will hide ARP traffic, which may be exactly the packet you wanted when investigating address resolution.

Verify any host filter by compiling it with `-d` and by running a short capture while generating controlled traffic.

```bash
# Compile and inspect
tcpdump -d -- 'src host 192.168.56.10 and ip'

# Controlled test
ping -c 2 192.168.56.10
sudo tcpdump -i eth1 -n -c 4 -- 'host 192.168.56.10'
```

## Security considerations

Host filters are a way to limit exposure. In a lab with multiple machines, filtering to a single target address means your capture file is less likely to contain unrelated traffic. Still treat the file as sensitive, because credentials may travel in clear text to that target. Use dummy credentials only.

From a defensive point of view, understanding host filters helps you interpret alerts from tools that use the same language. An intrusion detection rule that watches a specific host is subject to the same direction and protocol defaults you have learned here. Knowing whether an alert rule matches both directions prevents misreading it.

## Automation example

A Bash script can accept a host address as an argument, validate the filter by compiling it, and capture a fixed number of packets.

```bash
#!/bin/bash
set -euo pipefail
TARGET="${1:?usage: capture-host.sh <ip>}"
IFACE="eth1"
FILTER="host ${TARGET}"
tcpdump -d -i "$IFACE" -- "$FILTER" >/dev/null
sudo tcpdump -i "$IFACE" -n -c 50 -w "host-${TARGET}.pcap" -- "$FILTER"
```

The Python equivalent avoids shell quoting and records the compiled program for evidence.

```python
import subprocess
import sys

target = sys.argv[1]
flt = f"host {target}"
cmd = ["tcpdump", "-d", "-i", "eth1", "--", flt]
subprocess.run(cmd, check=True, stdout=subprocess.DEVNULL)
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-c", "50",
                "-w", f"host-{target}.pcap", "--", flt], check=True)
```

Both examples assume an authorized lab interface and passwordless sudo or a root process.

## Summary

The `host` primitive matches either direction across ARP, IPv4, and IPv6 by default. Add `src` or `dst` for direction, `ip` or `ip6` for address family, and use numeric addresses for predictable results. Use `ether host` for MAC-level matching and remember that it is not meaningful on the cooked `any` interface. Verify with `-d` and controlled traffic.

## Name resolution behaviour in detail

Understanding when names are resolved prevents a class of confusing failures. There are two separate moments to consider: filter compilation and output printing.

During filter compilation, a name in `host lab-target` is resolved immediately using the system resolver, typically DNS and the hosts file. If resolution fails, the filter is invalid and tcpdump reports an error before capturing anything. This happens even if `-n` is present on the command line, because `-n` affects output, not the filter source.

During output printing, tcpdump normally performs a reverse lookup for each address it displays. This can be slow and can generate significant DNS traffic. The `-n` option disables that reverse lookup, producing numeric output.

```bash
# Filter uses a name, output is numeric
sudo tcpdump -i eth1 -n -- 'host lab-target'

# Both filter and output numeric, fully deterministic
sudo tcpdump -i eth1 -n -- 'host 192.168.56.10'
```

The practical rule is simple: use names only when you are certain resolution works, and always add `-n` for predictable output. In an isolated lab without DNS, numeric addresses are the only reliable choice.

The `-N` option is a related but different control. It suppresses domain qualification of host names in output, so a host might print as `nic` instead of `nic.ddn.mil`. It does not help when name resolution is unavailable.

## Host filters in real investigations

Host filters are often the first tool used when following up on an alert. Suppose a lab monitoring system reports unusual connections from 192.168.56.10. A useful sequence moves from breadth to specificity.

```bash
# 1. Confirm the host is active at all
sudo tcpdump -i eth1 -n -c 20 -- 'host 192.168.56.10'

# 2. Restrict to IPv4 to remove ARP noise
sudo tcpdump -i eth1 -n -c 20 -- 'ip host 192.168.56.10'

# 3. Examine only traffic leaving the host
sudo tcpdump -i eth1 -n -c 20 -- 'src host 192.168.56.10'

# 4. Add a protocol of interest
sudo tcpdump -i eth1 -n -c 20 -- 'src host 192.168.56.10 and tcp port 443'
```

At each step the question becomes narrower. Starting narrow risks missing the context that explains the alert, so begin broad and reduce deliberately.

Direction matters throughout. An unqualified `host` matches both requests and replies. If you are trying to determine whether a host initiated a connection, the SYN flag combined with `src host` is more informative than the address alone.

```bash
# Connections initiated by one host
sudo tcpdump -i eth1 -n -- 'src host 192.168.56.10 and tcp[tcpflags] & tcp-syn != 0'
```

Remember the limits. On a switched network, capturing on a third machine will not show traffic between two other machines unless a span port or hub is involved. The most reliable lab setup is to capture on one of the communicating hosts or on a host-only adapter that carries the traffic.

## Combining host filters with output options

Host filters become easier to interpret when paired with the right output options. Adding `-e` shows the MAC addresses involved, which helps confirm that an IP host filter and an Ethernet host filter refer to the same device. Adding `-q` shortens lines when the host is busy. Adding `-tt` produces epoch timestamps suitable for correlation with application logs.

```bash
# Host filter with link-layer and time detail
sudo tcpdump -i eth1 -n -e -tt -q -c 20 -- 'host 192.168.56.10'
```

This combination answers several questions at once: which device it is at layer two, when each packet occurred, and which conversations were active. See Packet-Output and Timestamp-Formats for the full set of display controls.

## References

- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [RFC 826 Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, November 1982. Accessed 2026-11-25.
- [Linux ip-address(8) manual page](https://man7.org/linux/man-pages/man8/ip-address.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
