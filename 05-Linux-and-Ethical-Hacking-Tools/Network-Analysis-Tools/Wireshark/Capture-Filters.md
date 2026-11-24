---
title: Capture Filters
aliases:
  - Wireshark Capture Filters
  - BPF Capture Filters
  - libpcap Filter Syntax
tags:
  - wireshark
  - tools
  - capture
  - filters
  - bpf
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Filters

> [!info]+ Key idea
>
> A capture filter is a small program written in libpcap or Berkeley Packet Filter syntax that runs in the operating system kernel and decides which packets are copied into the capture file. It is set before capture starts, it is fast, and it is permanent: packets rejected by a capture filter can never be recovered from that file.

## Introduction

When Wireshark captures live traffic, a filter can be applied at two different moments. A capture filter runs first, inside the kernel, and decides whether a packet is recorded at all. A display filter runs later, inside Wireshark, and decides which recorded packets are shown. This note covers the first kind. The companion note [[Display-Filters]] covers the second.

Capture filters grew out of the Berkeley Packet Filter work at Lawrence Berkeley Laboratory in the early 1990s. BPF defined a small virtual machine and an instruction set for inspecting packet bytes. The `tcpdump` tool popularised the human-readable filter language that compiles into BPF bytecode, and libpcap carried that language into Wireshark. On Windows, Npcap provides the same interface. When you type a capture filter in Wireshark, the text is compiled into BPF bytecode and handed to the kernel.

> [!warning]+ Authorized use only
>
> All capture examples here use the loopback interface or a host-only lab adapter on `192.168.56.0/24`, or operate on prepared capture files. Never capture on networks you do not own or are not authorized to monitor.

## Why Capture Filters Are Different

The distinction matters for three reasons.

First, timing. A capture filter is applied while packets arrive. A display filter is applied when you read the file, and you can change it as often as you like.

Second, location. A capture filter executes in kernel space before the packet is copied to user space. A display filter executes in user space against the fully dissected protocol tree.

Third, power. A capture filter understands a limited set of fields, mainly addresses, ports, protocol types, and raw byte offsets. A display filter can test thousands of named protocol fields such as `dns.qry.name` or `http.request.method`.

```mermaid
flowchart TD
    A["Frame arrives at network adapter"] --> B{"Capture filter in kernel"}
    B -->|Reject| C["Discarded, never stored"]
    B -->|Accept| D["Written to capture file"]
    D --> E["Dissected into protocol tree"]
    E --> F{"Display filter in Wireshark"}
    F -->|Reject| G["Hidden from view but still in file"]
    F -->|Accept| H["Visible in packet list"]
```

The diagram captures the essential rule: a rejected capture-filter packet disappears completely, while a rejected display-filter packet remains in the file.

| Property | Capture filter | Display filter |
|---|---|---|
| Syntax family | libpcap or BPF | Wireshark display filter language |
| Applied by | Kernel via libpcap or Npcap | Wireshark dissection engine |
| Applied when | Before or during capture | After capture, any time |
| Can be changed later | No | Yes |
| Field coverage | Addresses, ports, protocols, offsets | Thousands of named protocol fields |
| Typical option | `-f` in TShark | `-Y` in TShark |
| Performance effect | Reduces capture load | Adds analysis load |

## The BPF View of a Packet

To understand why a capture filter matches, it helps to know what the kernel sees. BPF receives the raw frame, starting at the link-layer header. For Ethernet that means the first bytes are the destination MAC address, then the source MAC address, then the EtherType. The filter program can load bytes at fixed offsets, compare them with constants, and combine tests with logical operators.

Primitives such as `ip`, `tcp`, and `port 80` are convenient shorthand that libpcap expands into these byte tests. For example, `ip` checks that the EtherType field equals `0x0800`. `tcp` additionally checks the IP protocol field equals 6. `port 80` reads the source or destination port in the transport header. Knowing this explains two common surprises: a filter on `tcp port 80` will not match TCP traffic carried inside a tunnel unless the outer header has those values, and a filter written for Ethernet may fail on a capture with a different link-layer type.

## Syntax Basics

A capture filter expression is built from primitives combined with `and`, `or`, and `not`, with parentheses for grouping.

Primitives usually consist of optional qualifiers followed by an identifier:

- Type qualifiers say what the identifier is: `host`, `net`, `port`, or `portrange`.
- Direction qualifiers say which side to check: `src`, `dst`, `src or dst`, and `src and dst`.
- Protocol qualifiers restrict the protocol: `ether`, `ip`, `ip6`, `arp`, `tcp`, `udp`, `icmp`, `icmp6`, and others.

If you omit a qualifier, libpcap applies a sensible default. A bare address such as `192.168.56.10` is treated as `host 192.168.56.10`. A bare port number such as `80` is treated as `port 80`.

```bash
# Capture anything involving one lab host, in either direction
tshark -i lo -f "host 127.0.0.1" -c 10

# Capture only packets sent to a lab address
tshark -i enp0s8 -f "dst host 192.168.56.10" -c 10

# Capture only packets from a lab address
tshark -i enp0s8 -f "src net 192.168.56.0/24" -c 10

# Capture TCP traffic on the local HTTP lab port
tshark -i lo -f "tcp port 8000" -c 10
```

Each filter in a TShark live capture is given with `-f` and must be quoted if it contains spaces. The `-c` option stops after a fixed number of packets so the lab does not run indefinitely.

## Realistic Examples and Why They Match

The following examples are the ones you will actually use. For each, the reason for the match is explained so that you can predict behaviour instead of copying blindly.

`host 192.168.56.10` matches any packet where either the source or the destination IP address equals that value. The `host` qualifier applies to both directions by default. Therefore a request from the host and a reply to it both match. If you want only one direction, write `src host 192.168.56.10` or `dst host 192.168.56.10`.

`net 192.168.56.0/24` matches packets whose source or destination address falls inside that subnet. The mask length after the slash counts network bits. This is broader than `host` and is useful when you want all traffic involving the lab segment.

`tcp port 443` matches TCP segments whose source or destination port is 443. The `tcp` qualifier is important: without it, `port 443` would also match UDP datagrams on port 443, which some applications use. The match is based on the port number in the TCP header, not on any interpretation of the payload.

`src port 53 and udp` matches UDP datagrams sent from a DNS server port. It will not match replies that use an ephemeral source port and destination port 53, because the direction qualifier is on the source. This is a frequent source of confusion: DNS requests have destination port 53, while responses have source port 53.

`tcp port 80 or tcp port 443` matches web traffic on either classic HTTP or HTTPS ports. Because `or` has lower precedence than implicit grouping, it is clearer to write `(tcp port 80) or (tcp port 443)`. Parentheses are always safer in longer expressions.

`not arp` matches every frame except Address Resolution Protocol frames. It is useful when you want to focus on IP traffic without typing a long list of protocols. Remember that `not` excludes only ARP; IPv6 neighbour discovery frames still pass.

`ether host 00:11:22:33:44:55` matches frames whose source or destination MAC address equals the given value. This works at layer two and does not depend on IP. It is useful when the IP address has not been assigned yet, for example while studying DHCP.

`icmp[0] = 8` matches ICMP packets whose first byte of the ICMP header equals 8, the value for an echo request. The bracket notation reads a raw byte offset from the start of the protocol header, and `=` is the BPF comparison operator. This illustrates how capture filters reach into protocol fields without knowing their names.

`tcp[tcpflags] & tcp-syn != 0` matches TCP segments with the SYN flag set. BPF supports named byte offsets for common protocol fields, and the bitwise AND tests a mask against the flag byte. It is the capture-filter equivalent of the display filter `tcp.flags.syn == 1`.

`vlan 10` matches frames tagged with VLAN identifier 10 on systems where libpcap supports the keyword. Where it is not supported, an offset-based expression is needed. Check your libpcap version if the keyword is rejected.

`greater 1000` matches frames longer than 1000 bytes. The related `less` primitive matches shorter frames. These are handy for finding large transfers in a lab capture without inspecting every packet.

```bash
# Only DNS queries and replies involving the lab network
tshark -i enp0s8 -f "udp port 53 and net 192.168.56.0/24" -c 20 -w lab-dns.pcapng

# Only TCP SYNs, a compact way to find connection attempts
tshark -i enp0s8 -f "tcp[tcpflags] & tcp-syn != 0" -c 20 -w lab-syns.pcapng

# Exclude ARP and ICMP to focus on application traffic
tshark -i enp0s8 -f "not arp and not icmp" -a duration:15 -w lab-app.pcapng

# Combine a host and two ports with explicit grouping
tshark -i lo -f "host 127.0.0.1 and (port 8000 or port 443)" -c 20
```

For each of these, ask two questions when checking a result. First, did the packet reach the interface at all? Second, does its header contain the value the primitive tests? If the answer to either is no, the filter correctly matched nothing.

## Capturing Versus Reading a File

TShark uses different options depending on whether it is capturing or reading.

```bash
# Live capture with a capture filter
tshark -i lo -f "tcp port 8000" -c 10

# Reading a saved file with a display filter
tshark -r lab-http.pcapng -Y "http.request.method == \"GET\""

# A capture filter cannot be used when reading a saved file
# The correct tool here is -Y, not -f
```

Applying `-f` to a file does nothing useful because there is no kernel capture stage. This is a common mistake when scripts are adapted from live capture to offline analysis.

Note also that when TShark writes packets to a file with `-w`, display filters are not applied to the saved output in the way you might expect. Use a capture filter `-f` to limit what is saved during a live capture, or use `-Y` when reading to produce a new file with `editcap` or a second TShark pass.

## Using Capture Filters in the Graphical Interface

In Wireshark, choose Capture, then Capture Options, and type the filter in the Enter Capture Filter field. The dialog also offers named capture filters that can be selected from a list. The Compiled Filter Output dialog shows the generated BPF bytecode, which is valuable when a filter behaves unexpectedly. If the filter does not compile, the interface shows an error and capture does not start.

After a capture, the filter is not stored as an active filter in the file. To reproduce a selection later you must use a display filter. Store the capture-filter text in your notes if you need to repeat the capture.

## Prepared PCAP Exercise

This exercise creates its own traffic and uses capture filters at every stage.

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1` in a lab directory.
2. Start a capture with `tshark -i lo -f "tcp port 8000" -c 30 -w lab-filtered.pcapng`.
3. From another terminal, run `curl http://127.0.0.1:8000/` twice.
4. When the capture finishes, print summaries with `tshark -r lab-filtered.pcapng`.
5. Apply the display filter `tcp.flags.syn == 1` to the same file and confirm that only connection-opening packets appear.
6. Start a second capture with `tshark -i lo -f "udp" -a duration:5 -w lab-udp-only.pcapng` and repeat the curl requests. Confirm that the file contains no HTTP packets because the capture filter rejected every TCP segment before it was stored.

```mermaid
flowchart TD
    A["Start capture with tcp port 8000"] --> B["Generate local HTTP requests"]
    B --> C["File contains TCP on port 8000 only"]
    C --> D["Display filter selects SYNs from that file"]
    A --> E["Separate capture with udp filter"]
    E --> F["HTTP requests are rejected by kernel"]
    F --> G["File contains no HTTP packets"]
```

The last branch demonstrates the permanent nature of a capture filter. No display filter applied later can recover the HTTP packets that were never written.

## Automation with Python

A Python helper can build capture filters from lab parameters and run TShark with them. The script avoids shell string interpolation problems by passing arguments as a list.

```python
"""Capture lab traffic with a generated BPF filter and summarise the result."""
import subprocess

HOST = "127.0.0.1"
PORT = 8000
CAPTURE = "lab-generated.pcapng"

# Build the filter from a template. Values are fixed lab constants here.
expression = f"host {HOST} and tcp port {PORT}"

command = [
    "tshark", "-i", "lo", "-f", expression,
    "-c", "30", "-w", CAPTURE,
]
subprocess.run(command, capture_output=True, text=True, check=True)

fields = subprocess.run(
    [
        "tshark", "-r", CAPTURE,
        "-T", "fields", "-E", "header=y", "-E", "separator=,",
        "-e", "frame.number", "-e", "ip.src", "-e", "tcp.srcport",
        "-e", "tcp.dstport", "-e", "tcp.flags.str",
    ],
    capture_output=True, text=True, check=True,
)
print(fields.stdout)
```

The filter is assembled from constants that belong to the lab. In a real tool you would validate any user-supplied value against a strict allow-list before inserting it into a filter string, because BPF text is code. The second TShark call reads the saved file and emits CSV with a header row; `tcp.flags.str` gives a human-readable flag summary such as `SYN` or `ACK`.

A second script shows how to verify why a capture filter matched by comparing the kernel view with the dissected view.

```python
"""Compare a BPF-decided capture with TShark's dissected field view."""
import csv
import io
import subprocess

CAPTURE = "lab-filtered.pcapng"

result = subprocess.run(
    [
        "tshark", "-r", CAPTURE,
        "-T", "fields", "-E", "header=y", "-E", "separator=,",
        "-e", "frame.number", "-e", "ip.src", "-e", "ip.dst",
        "-e", "tcp.srcport", "-e", "tcp.dstport",
    ],
    capture_output=True, text=True, check=True,
)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

for row in rows:
    reason = "source port 8000" if row["tcp.srcport"] == "8000" else "destination port 8000"
    print(
        f"frame {row['frame.number']}: "
        f"{row['ip.src']} to {row['ip.dst']} matched because {reason}"
    )
```

This uses Python's standard `csv` module to parse TShark's field output. It explains each match in plain language, which is exactly the habit you should build when learning filters.

## Common Errors and Troubleshooting

A filter that fails to compile produces an error before the capture starts. Check spelling, parentheses, and the availability of keywords such as `vlan` in your libpcap version.

A filter that compiles but returns nothing usually means the traffic never reached the interface. Confirm with a broad filter such as `ip` or `arp`, and check the interface selection described in [[Capture-Interfaces]].

A filter that returns more than expected is often missing a direction qualifier. Remember that `host` and `port` mean either direction.

A filter that works on Ethernet but not on a virtual interface may depend on the link-layer type. Use `capinfos` to inspect the file and adjust to offset-based expressions if necessary.

When a capture filter seems to be ignored, verify that you used `-f` for a live capture rather than `-Y`, and that you are not reading a file.

## Performance and Limitations

Capture filters are the most efficient way to reduce load because they run in the kernel. Prefer them when you know in advance that you only need a protocol, host, or port. The trade-off is irreversibility: if you are unsure, capture broadly to a file and use display filters instead.

BPF programs have limits on size and complexity on some platforms, and not every named protocol field is accessible. For conditions that depend on decoded content, such as a DNS name or an HTTP method, a display filter is required. A common compromise is to capture with a broad BPF filter such as `tcp port 80` and then narrow with a display filter such as `http.request.method == "POST"`.

## Summary

Capture filters are kernel-level BPF programs written in libpcap syntax. They decide what is stored, they are fast, and they cannot be undone. Learn the qualifiers `host`, `net`, `port`, `src`, `dst`, and the protocol names, then practise explaining why each packet matched. Keep display filters in mind as the complementary tool for everything that needs decoded fields.

## References

- [Wireshark CaptureFilters wiki](https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters) — Wireshark Foundation, current. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — The Tcpdump Group, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, Filtering While Capturing](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
