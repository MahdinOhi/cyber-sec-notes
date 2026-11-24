---
title: Packet Filtering Fundamentals
aliases:
  - BPF Filters
  - Capture Filters versus Display Filters
  - tcpdump Filter Syntax
tags:
  - packet-analysis
  - filtering
  - bpf
  - tcpdump
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Filtering Fundamentals

> [!info]+ Key idea
>
> A filter selects which packets you keep. Capture filters run before or during capture using a compact language compiled into a BPF program, while display filters run after decoding using Wireshark's richer field-based language. Knowing which one to use, and understanding that they are not interchangeable, is the difference between a fast precise capture and a slow incomplete one.

## Why filtering matters

A busy network can produce millions of packets per minute. Capturing all of them fills disks, slows analysis, and may cause the capture host to drop frames, as explained in [[Packet-Capture-Linux]]. Filtering reduces the problem at two different points in the pipeline.

A capture filter is applied as early as possible, often inside the kernel, so unmatched frames are discarded before they are copied to user space or written to disk. It uses the Berkeley Packet Filter language, usually shortened to BPF. A display filter is applied after packets have been captured and decoded, hiding packets that do not match while leaving them in the file. It uses Wireshark's display filter syntax.

```mermaid
flowchart TD
    WIRE["Frames arrive at the interface"]
    CAP["Capture filter compiled to BPF discards unmatched frames"]
    KERNEL["Kernel buffer receives matched frames"]
    FILE["Frames written to a capture file"]
    DISP["Display filter hides unmatched packets from view"]
    WIRE --> CAP
    CAP --> KERNEL
    KERNEL --> FILE
    FILE --> DISP
```

The diagram shows why the two filter types behave differently. A packet removed by a capture filter is gone forever; it cannot be recovered from the file. A packet hidden by a display filter is still in the file and can be revealed by changing the filter. When in doubt, capture broadly and filter narrowly during analysis, but do so only if the capture host can keep up without dropping frames.

## Berkeley Packet Filter basics

BPF originated in the early 1990s as a way to express packet selection rules and compile them into instructions for a small virtual machine in the kernel. Classic BPF, sometimes called cBPF, is the form used by libpcap capture filters. The extended BPF, or eBPF, is a modern, much more capable framework used for tracing, networking, and security. They share a name and ancestry but serve different purposes. This note focuses on classic BPF as used by tcpdump and libpcap.

A BPF program is a sequence of simple instructions that load bytes from a packet, compare them with constants, and either accept or reject the packet. libpcap compiles a human-readable filter expression into these instructions. The compiler can optimise the result, for example by reordering tests so that cheap, selective checks happen first.

A capture filter expression consists of one or more primitives combined with logical operators. The primitives fall into several groups.

- Type qualifiers specify what is being matched: `host`, `net`, `port`, and `portrange`.
- Direction qualifiers specify where the address applies: `src`, `dst`, `src or dst`, and `src and dst`.
- Protocol qualifiers restrict the protocol: `ether`, `ip`, `ip6`, `arp`, `tcp`, `udp`, `icmp`, `icmp6`, and others.
- Logical operators combine primitives: `and`, `or`, `not`, and parentheses for grouping.

> [!note]+ Parentheses and the shell
>
> In BPF expressions, parentheses have meaning to the filter language. In a shell, parentheses also have meaning, so the expression must be quoted. For example, use `tcpdump -i eth0 'host 10.0.0.5 and (port 80 or port 443)'`. Without quotes, the shell may interpret the parentheses and the command will fail or behave unexpectedly.

## Common capture filter examples

The following commands assume a lab interface such as `eth0` and authorized traffic on a private range. Each command is followed by an explanation of its parts.

```bash
# Capture all traffic to or from one lab host
sudo tcpdump -i eth0 -n host 192.168.56.10

# Capture TCP traffic to or from port 80 on one host
sudo tcpdump -i eth0 -n tcp and host 192.168.56.10 and port 80

# Capture ARP only, useful for studying address resolution
sudo tcpdump -i eth0 -n arp

# Capture traffic from one subnet to another, excluding SSH
sudo tcpdump -i eth0 -n 'src net 192.168.56.0/24 and dst net 10.0.0.0/24 and not port 22'

# Capture a single packet and print its raw bytes for study
sudo tcpdump -i eth0 -nn -c 1 -X
```

In the first command, `-i` selects the interface, `-n` disables name resolution so output is faster and more predictable, and `host` matches traffic in either direction. The second adds the `tcp` protocol qualifier and `port 80`. The third selects only ARP frames, which is helpful when studying [[ARP-Packet]]. The fourth shows grouping and negation; quotes protect the expression from the shell. The fifth uses `-c 1` to stop after one packet and `-X` to print the packet in hexadecimal and ASCII, which is useful for comparing bytes with a field table.

Privileges are required because the process needs `CAP_NET_RAW` and may change promiscuous mode, as described in [[Packet-Capture-Linux]]. Expected output is one line per packet with a timestamp, protocol, source, destination, and summary fields. Exact values depend on the lab. This output is illustrative and must not be invented in a report.

> [!warning]+ Common filter mistakes
>
> A `not port 22` filter still allows ARP and ICMP unless you also restrict the protocol, because those packets have no TCP or UDP port. Comparing a filter name with a display filter field name is another frequent error: `tcp.port == 80` is display filter syntax and is invalid as a capture filter. Verify a filter with `tcpdump -d 'expression'`, which prints the compiled BPF instructions without capturing, or simply try it on a known lab capture.

## Display filters in Wireshark and tshark

Display filters operate on decoded protocol fields and use a different language. The general form is `field operator value`, with operators such as `==`, `!=`, `>`, `<`, `contains`, and `matches`. Fields are named with dotted prefixes such as `ip.src`, `tcp.dstport`, and `dns.qry.name`. The presence of a field can be tested by naming it alone.

| Task | Display filter example |
|---|---|
| Show packets to or from one host | `ip.addr == 192.168.56.10` |
| Show TCP traffic on port 443 | `tcp.port == 443` |
| Show DNS queries only | `dns.flags.response == 0` |
| Show SYN packets without ACK | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Show frames shorter than 60 bytes | `frame.len < 60` |
| Combine with OR | `icmp || icmpv6` |

The logical operators in display filters are `&&`, `||`, and `!`, and parentheses group terms. This differs from BPF, which uses the words `and`, `or`, and `not`. Mixing the two styles is a common beginner error.

Display filters can reference bytes at an offset, for example `eth.src[0] & 1` to test the multicast bit in the first byte of a source MAC address, as used in [[MAC-Addresses]]. They also support comparisons between two fields in the same packet, which is powerful for consistency checks.

```bash
# Read a file and apply a display filter, printing selected fields
tshark -r lab.pcap -Y "tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields -e ip.src -e tcp.dstport

# Test a display filter by counting matching packets
tshark -r lab.pcap -Y "dns" -T fields -e frame.number | wc -l

# Write only matching packets to a new capture file
tshark -r lab.pcap -Y "ip.addr == 192.168.56.10" -w filtered.pcap
```

In the first command, `-r` reads the file, `-Y` applies a display filter, and `-T fields` with `-e` prints named fields as columns. The second counts matching packets with `wc -l`, which is a quick sanity check. The third writes matching packets to a new file; note that the output is a capture file, not a text report. These commands assume tshark 4.x; field names are documented in the Wireshark display filter reference and have changed between releases, so verify them locally.

## Python filtering with Scapy and dpkt

Python gives finer control than a command-line filter and is the basis for the automation in [[Packet-Analysis-Automation]]. Scapy can apply a BPF-style filter through libpcap, and dpkt lets you implement logic directly in code.

```python
from scapy.all import sniff

pkts = sniff(offline="lab.pcap", filter="tcp port 443", store=True)
print(f"matched {len(pkts)} packets")
```

The `filter` argument uses BPF syntax, so it is the same language as a tcpdump capture filter, applied here to a saved file through libpcap. `offline` reads the file instead of a live interface. `store=True` keeps the packets in memory, which is fine for small files. Remember that filter names and field names are different: `tcp port 443` is BPF; `tcp.port == 443` is a Wireshark display filter.

```python
import dpkt

with open("lab.pcap", "rb") as fh:
    for ts, buf in dpkt.pcap.Reader(fh):
        eth = dpkt.ethernet.Ethernet(buf)
        if not isinstance(eth.data, dpkt.ip.IP):
            continue
        ip = eth.data
        if ip.p != dpkt.ip.IP_PROTO_TCP:
            continue
        tcp = ip.data
        if tcp.dport == 443 or tcp.sport == 443:
            print(ts, ip.src.hex(), ip.dst.hex())
```

The dpkt version parses each layer explicitly. `dpkt.pcap.Reader` yields timestamps and raw buffers. The checks skip non-IPv4 and non-TCP packets, then test the ports. This is more code than a BPF string, but it allows arbitrary logic such as combining conditions across multiple fields or maintaining state between packets. dpkt is fast and suitable for large files, as discussed in [[PCAP-Analysis]].

> [!tip]+ Choose the right layer
>
> Use a capture filter to reduce a live capture when the capture host cannot keep up. Use a display filter for interactive exploration of a file. Use Python when the question needs computation, state, or output that a filter cannot express. Combining all three is normal: capture narrowly, explore with display filters, then automate the repeated checks in Python.

## Security analysis of filtering

Filters are not neutral. An overly narrow filter can hide the very packets that matter, and an attacker can exploit an analyst's assumptions.

- A filter on port 443 misses HTTPS on another port and QUIC traffic over UDP, so it does not capture all encrypted web traffic.
- A filter on a specific host misses traffic from a second compromised host or from a spoofed source.
- A capture filter that excludes ARP or ICMP removes evidence of spoofing and reconnaissance, as described in [[ARP-Packet]] and [[ICMP-Packet]].
- A display filter based on a single field name can be fooled if a dissector misdecodes a packet. Verify field values against raw bytes when a finding is important.
- Filters that rely on decoded layers will not match malformed packets that the dissector cannot parse. Raw byte filters or byte-offset filters are needed in those cases.

Detection rules built from filters must be validated against both normal and attack traffic. A rule that fires on every SYN packet will be useless on a busy network; one that fires on a rare flag combination may be brittle. The discipline of building, testing, and tuning rules is the subject of [[Anomaly-Detection-Packets]].

> [!warning]+ Authorized lab only
>
> Validate filters against captures generated in your own lab on private ranges such as 10.0.0.0/24, or against prepared captures. Never point a live capture at traffic you are not authorized to monitor. When a filter is used in a detection rule, document the environment it was tuned for so that others do not assume it is universally valid.

## Practical lab workflow

1. Generate a small mixed capture in the lab containing DNS, TCP, ICMP, and ARP traffic using `ping`, `dig`, and a local web request.
2. Apply a BPF capture filter with tcpdump and confirm that only the expected protocols are written to the file.
3. Use `tcpdump -d` to display the compiled BPF program for that filter and observe the byte comparisons it performs.
4. Open the file in tshark and apply equivalent display filters, noting the different syntax.
5. Reproduce the same selection with a Scapy BPF filter and with a dpkt loop, and compare the counts.
6. Deliberately apply a too-narrow filter and record which evidence is lost, then correct it.
7. Remove test files and restore interface settings during cleanup.

## Advanced considerations

BPF has limits. Classic BPF programs are limited in length and in the operations available, so very complex selection must be done in user space. The virtual machine checks bounded memory accesses, which makes it safe to run kernel-side but also restricts what it can express. eBPF lifts many of these limits and is used by modern tools, but the capture filter syntax exposed by libpcap remains classic BPF for compatibility.

Filter performance depends on selectivity and ordering. A filter that tests a rare, cheap condition first reduces work. libpcap's compiler performs some optimisation, but an analyst can help by putting the most selective terms early and by avoiding expensive operations such as regular-expression matching in a capture filter, which classic BPF does not support at all.

Virtualised and tunneled traffic changes where fields appear. A filter on inner IP addresses will not match a packet captured on the underlay of a VXLAN network, because those addresses are inside the encapsulated payload. Filters must be written for the capture point, a point reinforced in [[Packet-Capture-Linux]].

## Worked example: building a filter step by step

Suppose the question is which lab host is generating ARP traffic, and whether any of it is forged. Start broad and narrow gradually.

First capture only ARP, because the protocol qualifier is cheap and selective: `sudo tcpdump -i eth0 -n arp`. This removes all IP traffic from the file. If the capture is large, add a count with `-c` so the file does not grow without limit.

Next restrict by host if the question is about one machine: `arp and host 192.168.56.10`. Notice that `host` with ARP matches the IP addresses inside the ARP payload, not an IP header, because ARP frames have no IP header. The BPF compiler knows how to look inside ARP for the host primitive.

Then ask a question the basic filter cannot answer, such as whether the ARP sender hardware address differs from the Ethernet source. That requires a display filter on a saved file: `arp.src.hw_mac != eth.src`. Run it with tshark and print both fields so the mismatch is visible. This is the consistency check described in [[ARP-Packet]].

Finally, automate the repeated version in Python, using the BPF filter to reduce the data before the consistency check runs. The Scapy `sniff` function accepts a `filter` argument, so the same BPF expression selects the packets and the Python code performs the comparison. This layering, capture filter first, display filter second, script third, is the pattern used throughout the module.

A useful habit is to test a filter on a small capture with `-c 10` before running it on a large one. If the output is empty or unexpectedly large, the expression is wrong. The `tcpdump -d` command prints the compiled BPF program and is a quick way to confirm that the compiler interpreted the expression as intended.

## Where to go next

Read [[Packet-Capture-Linux]] for the path that capture filters influence, [[PCAP-Analysis]] for reading and writing capture files, [[Packet-Analysis-Automation]] for larger Python workflows, and the `tcpdump/` and `Wireshark/` subdirectories for tool-specific reference.

## References

- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [pcap-filter(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pcap-filter.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark Display Filters reference](https://www.wireshark.org/docs/dfref/) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Wireshark User Guide: Filtering Packets](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [BPF and the Berkeley Packet Filter documentation](https://www.tcpdump.org/papers/bpf-usenix93.pdf) — McCanne and Jacobson, 1993. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
