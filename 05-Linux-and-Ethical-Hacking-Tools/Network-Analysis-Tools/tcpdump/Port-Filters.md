---
title: Port Filters in tcpdump
aliases:
  - tcpdump port Primitive
  - Filtering by Port Number
  - tcpdump portrange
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

# Port Filters in tcpdump

> [!info]+ Key idea
>
> The `port` primitive matches a source or destination port across TCP, UDP, and SCTP unless you qualify it with one protocol. `portrange` matches an inclusive range. Port filters imply the first fragment or no fragmentation for IPv4, so later fragments will not match, and service names check the protocol as well as the number.

## The basic port primitive

The syntax is `port portnamenum`, where the value may be a number or a name from `/etc/services`. The type qualifier `port` is mandatory, but the direction qualifier is optional and defaults to `src or dst`.

```bash
# Traffic to or from port 80 on any of the default protocols
sudo tcpdump -i eth1 -n -- 'port 80'

# Only packets sent to port 80
sudo tcpdump -i eth1 -n -- 'dst port 80'

# Only packets sent from port 80
sudo tcpdump -i eth1 -n -- 'src port 80'
```

The effect is to match the port value in the transport header. No special privilege is needed to compile the filter; live capture needs root or CAP_NET_RAW. Output is the normal packet description. Verification is to generate a connection to a known local service, for example a web server on port 80, and confirm the packets appear.

The most common surprise is the implicit protocol set. The manual states that `port 53` means TCP, UDP, or SCTP port 53. This is why a DNS filter often shows more than expected. To be precise, add a protocol qualifier.

```bash
# DNS over UDP only
sudo tcpdump -i eth1 -n -- 'udp port 53'

# DNS over TCP only
sudo tcpdump -i eth1 -n -- 'tcp port 53'

# Both, written explicitly
sudo tcpdump -i eth1 -n -- 'tcp port 53 or udp port 53'
```

## Protocol qualifiers on ports

A port primitive may be qualified with `tcp`, `udp`, or `sctp`. It cannot be qualified with IPv4 or IPv6 in the same primitive, but you can combine it with an IP version primitive.

```bash
# TCP port 443
sudo tcpdump -i eth1 -n -- 'tcp port 443'

# UDP port 123
sudo tcpdump -i eth1 -n -- 'udp port 123'

# IPv4 only, expressed by combining primitives
sudo tcpdump -i eth1 -n -- 'ip and tcp dst port 443'
```

The last example is the manual's recommended pattern: combine `ip` as a separate primitive because `ip port` is not valid in one primitive. This is a clean illustration of the rule that a port cannot take a layer-three protocol qualifier directly.

## Names versus numbers

When a name from `/etc/services` is used, libpcap checks both the port number and the protocol. When a number is used, only the port number is checked. The manual gives two instructive examples. `dst port 513` matches both TCP login traffic and UDP who traffic because 513 is assigned to both under different names. `port domain` matches both TCP and UDP port 53 because the name domain is defined for both protocols.

```bash
# Number: matches both TCP and UDP 513
sudo tcpdump -i eth1 -n -- 'dst port 513'

# Name: checks the protocol recorded in /etc/services
sudo tcpdump -i eth1 -n -- 'port domain'
```

An ambiguous name behaves like a number, checking only the port value. This is another reason numeric ports are more predictable in documentation. In a lab note, prefer `tcp port 80` over `port http` because the protocol is explicit.

## The portrange primitive

`portrange n1-n2` matches an inclusive range of port numbers. The two endpoints may be given in either order, and if they are equal the primitive behaves like `port`. All the direction and protocol rules of `port` apply.

```bash
# Ephemeral client port range
sudo tcpdump -i eth1 -n -- 'tcp portrange 49152-65535'

# A small lab service range
sudo tcpdump -i eth1 -n -- 'portrange 8000-8010'

# Only destination ports in the range
sudo tcpdump -i eth1 -n -- 'dst portrange 8000-8010'
```

This primitive is useful for spotting scanning activity, where an attacker cycles through many destination ports in a short time. A capture filtered to a port range can reveal the pattern without recording all traffic.

## Fragmentation and its limits

The manual states that for IPv4, `port` implies the packet is the first fragment or is not fragmented. A fragmented IP datagram carries the TCP or UDP header only in the first fragment; later fragments contain only IP header fields and payload bytes. A port filter therefore cannot match those later fragments, because the port number is not present in the packet being examined.

For IPv6, `port` implies the packet does not use extension headers such as Routing, Fragment, or Destination Options. Packets with those headers are excluded from a simple port filter.

```bash
# This will not capture later fragments of a fragmented conversation
sudo tcpdump -i eth1 -n -- 'tcp port 80'

# To investigate fragmentation, filter on IP directly
sudo tcpdump -i eth1 -n -v -- 'ip[6:2] & 0x1fff != 0'
```

The second example uses a byte accessor to test the IP fragment offset field and is illustrative of how to shift from port-level to IP-level inspection. Compile it with `-d` before use and verify against a controlled capture. The security implication is important: an attacker can evade a port-based capture by fragmenting packets, so a filter that looks complete may silently miss traffic.

## Combining ports with hosts and networks

Port filters become precise when combined with address primitives. The typical lab pattern is a host and a port, which isolates one conversation.

```bash
# Web traffic to a specific lab target
sudo tcpdump -i eth1 -n -- 'dst host 192.168.56.10 and tcp dst port 80'

# Any traffic from the target on a service port
sudo tcpdump -i eth1 -n -- 'src host 192.168.56.10 and tcp port 22'

# Traffic inside a subnet on a given port
sudo tcpdump -i eth1 -n -- 'net 192.168.56.0/24 and tcp port 443'
```

Direction qualifiers on both primitives matter. In the first example, `dst host` and `dst port` together mean traffic sent to the target web service, which excludes the replies. If you want the whole conversation, remove the `dst` qualifiers and match both directions.

A common mistake is to combine a port with a protocol in a way that leaves the other primitives unqualified. In `tcp port 80 or 443`, the second term is unqualified and matches TCP, UDP, or SCTP. Write `tcp port 80 or tcp port 443` or the shorthand `tcp port 80 or 443` depending on the intended meaning, and verify with `-d`.

## What the compiled filter looks like

At the BPF level, a port match loads the source or destination port field from the transport header and compares it with a constant. A protocol-qualified filter first checks the IP protocol field or the EtherType. A range check becomes two comparisons.

```mermaid
flowchart TD
    A["Check IP protocol field"] --> B{"Protocol is TCP"}
    B -->|No| C{"Protocol is UDP or SCTP if unqualified"}
    B -->|Yes| D["Load destination port"]
    C -->|Yes| D
    C -->|No| E["Discard packet"]
    D --> F{"Port equals target"}
    F -->|Yes| G["Keep packet"]
    F -->|No| E
```

Inspecting this with `-d` confirms which header offsets are used and whether the protocol check comes before the port check. That order matters for performance on busy links.

## Troubleshooting port filters

An empty capture with a port filter usually has one of these causes. The service may be listening on a different port than assumed, so confirm with `ss -tuln` on the lab server. The transport protocol may differ; HTTP is TCP, DNS is often UDP, and a name may hide the protocol. The direction may be wrong; try an unqualified port. The packets may be fragments or use IPv6 extension headers, which a port filter excludes. Or the interface may be wrong.

Unexpected traffic is usually explained by the implicit protocol set or by a service name that spans protocols. Add `tcp` or `udp` explicitly. If you see only one side of a conversation, remove a `src` or `dst` qualifier.

Drops at exit indicate the filter is too broad. Combine the port with a host or narrow the protocol. For high-rate traffic on a single port, increase the buffer with `-B`.

```bash
# Check which ports are actually listening on a lab server
ss -tuln

# Compile and test the intended filter
tcpdump -d -i eth1 -- 'tcp dst port 80 and dst host 192.168.56.10'
sudo tcpdump -i eth1 -n -c 10 -- 'tcp port 80'
```

## Security considerations

Port-based filters are central to both attack and defence. A student learning about scanning can use a port range filter to observe a scan from another lab machine. A defender writing detection rules must remember that a port number does not identify an application: any program can bind to any port, and protocols can run on non-standard ports. A rule that assumes port 80 is always HTTP will miss traffic and may raise false alerts.

Fragmentation is an evasion technique precisely because it defeats simple port filters. For a fuller picture, combine port filters with periodic unfiltered captures or with IP-level checks, accepting the extra volume. As always, capture only in authorized lab environments and handle files as sensitive data.

## Automation example

A Bash helper can accept a protocol and port, verify the compiled filter, and record a bounded capture.

```bash
#!/bin/bash
set -euo pipefail
PROTO="${1:?usage: capture-port.sh tcp|udp <port>}"
PORT="${2:?missing port}"
IFACE="eth1"
FILTER="${PROTO} port ${PORT}"
tcpdump -d -i "$IFACE" -- "$FILTER" >/dev/null
sudo tcpdump -i "$IFACE" -n -c 100 -w "port-${PORT}-$(date +%s).pcap" -- "$FILTER"
```

A Python version passes arguments as a list, which avoids shell interpretation of special characters, and logs the compiled bytecode.

```python
import subprocess
import sys

proto, port = sys.argv[1], sys.argv[2]
flt = f"{proto} port {port}"
compiled = subprocess.run(["tcpdump", "-d", "-i", "eth1", "--", flt],
                          capture_output=True, text=True, check=True)
print(compiled.stdout)
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-c", "100",
                "-w", f"port-{port}.pcap", "--", flt], check=True)
```

The input is intentionally narrow, accepting only tcp or udp as the protocol, which prevents a malformed filter string from being constructed.

## Summary

The `port` primitive matches source or destination ports across TCP, UDP, and SCTP by default. Add a protocol qualifier for precision, use `portrange` for inclusive ranges, and remember that service names check the protocol while numbers do not. IPv4 fragments after the first and IPv6 packets with extension headers are not matched. Combine ports with hosts or networks and verify with `-d`.

## Well-known, registered, and ephemeral ports

Port numbers are divided into ranges, and knowing the ranges helps you interpret filters. Ports 0 through 1023 are well-known ports assigned to common services. Ports 1024 through 49151 are registered ports used by applications that have registered with the numbering authority. Ports 49152 through 65535 are ephemeral ports, normally chosen by a client for the source side of a connection.

```bash
# Server side of a web conversation
sudo tcpdump -i eth1 -n -- 'tcp dst port 80'

# Client side, using ephemeral ports
sudo tcpdump -i eth1 -n -- 'tcp portrange 49152-65535'
```

When you filter on a server port with `dst port`, you see requests arriving. When you filter with `src port`, you see replies leaving. Filtering on `port` without a direction shows both, which is usually what you want for a full conversation.

Service names come from `/etc/services`, which maps names such as http, ssh, and domain to numbers and protocols. Because a name can be defined for more than one protocol, using a name can broaden a filter unexpectedly. Numbers plus explicit protocol qualifiers are more predictable.

## Port filters and network address translation

In a lab with NAT, the port observed on the wire may not be the port used by the application behind the router. A client on a private network might use source port 40000 internally while the router presents port 60000 externally. A capture taken inside the private network sees one value; a capture on the external side sees another.

This matters when correlating captures from two points. Agree on the observation point before comparing port numbers. If a conversation appears to use different ports at two locations, NAT or port forwarding is the likely explanation rather than a filter error.

```bash
# Capture inside the private lab network
sudo tcpdump -i eth1 -n -- 'host 192.168.56.10 and tcp port 8080'

# Capture on the external side of a NAT device
sudo tcpdump -i eth0 -n -- 'host 203.0.113.10 and tcp port 8080'
```

Use documentation addresses such as 192.168.56.0/24 and 203.0.113.0/24 in notes rather than real public addresses.

## Observing scans with port filters

A port scan produces a distinctive pattern: one source contacting many destination ports in rapid succession, often with TCP SYN packets. A range filter captures this without recording unrelated traffic.

```bash
# Watch a range of destination ports on a lab target
sudo tcpdump -i eth1 -n -c 200 -- 'dst host 192.168.56.10 and tcp portrange 1-1024'
```

Combine this with the flag idiom to isolate SYNs. The expression `tcp[tcpflags] & tcp-syn != 0` selects SYN-bearing packets, including SYN-ACKs, so adding `src host <scanner>` makes the direction unambiguous.

A defender should also understand evasion. An attacker can slow a scan to avoid rate thresholds, use fragmented packets that a port filter will not match, or target ports outside the range being watched. Port filters are a lens, not a complete view. Pair them with periodic broader captures and with IDS logs in a real detection workflow.

## Verifying a port filter against a known service

The quickest verification is to start a controlled service in the lab and connect to it from another machine. A simple Python HTTP server on a chosen port gives predictable traffic.

```bash
# On the lab target, serve on port 8000
python3 -m http.server 8000

# On the capture host, filter that port
sudo tcpdump -i eth1 -n -c 20 -- 'tcp port 8000'

# Generate a request from another terminal
curl http://192.168.56.10:8000/
```

If the request and response appear, the port filter and interface are correct. If nothing appears, check the interface with `-D`, confirm the server is listening with `ss -tuln`, and test the filter with `-d`. This controlled test removes ambiguity before you apply the filter to real traffic.

## References

- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [services(5) manual page](https://man7.org/linux/man-pages/man5/services.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 793 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-25.
- [Linux ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
