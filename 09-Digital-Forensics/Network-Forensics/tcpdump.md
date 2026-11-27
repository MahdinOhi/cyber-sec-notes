---
title: tcpdump
aliases:
  - tcpdump capture utility
  - Berkeley Packet Filter tool
tags:
  - digital-forensics
  - network-forensics
  - tool
  - command-line
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# tcpdump

> [!info]+ Key idea
>
> tcpdump is a lightweight command-line packet capture utility that records or displays packets using Berkeley Packet Filter syntax. In forensics it is valued for its low overhead, its precise capture filters, and its ability to write standard PCAP files on almost every Unix-like system.

## 1. Fundamentals

### Definition and purpose

tcpdump is a program that intercepts packets passing through a network interface and either prints a short description of each packet or writes the packets to a file. It was written in the late 1980s at Lawrence Berkeley National Laboratory and remains one of the most widely deployed network utilities. It is distributed under a BSD-style (Berkeley Software Distribution) licence.

The tool uses libpcap, the same packet capture library used by [[Wireshark]] and [[TShark]], to access the network interface. Its own contribution is the command-line interface and the BPF (Berkeley Packet Filter) syntax for selecting packets. BPF is a grammar for describing which packets to accept, expressed as combinations of host, network, port, and protocol terms.

In digital forensics tcpdump serves two roles. First, it acquires captures on systems where a graphical tool is unavailable or too heavy, such as a small sensor or a headless server. Second, it reads existing PCAP (Packet Capture) files for quick checks. The files it writes are standard and can be opened later in Wireshark for detailed analysis.

### Why it exists

A packet capture must be collected before it can be examined. Many systems do not have a desktop environment, so a graphical analyzer cannot run. tcpdump fills this gap with a small binary that can capture for hours with modest resource use. It is also scriptable, which makes it suitable for scheduled collection on a sensor.

tcpdump is not a deep protocol analyzer. It prints a summary line per packet and can show packet bytes with the `-X` or `-A` flags. For full protocol decoding the analyst opens the resulting file in Wireshark. Understanding this division of labour prevents the common mistake of expecting tcpdump to provide the same detail as a graphical dissector.

The tool has also kept its position because it is predictable. It does not rewrite files it reads, it does not perform name resolution when `-nn` is used, and its output format has remained stable across decades. In a forensic workflow predictability is valuable. An analyst can describe exactly what a command did without relying on a particular graphical layout. This is the same reason command-line tools are favoured in [[Forensic-Documentation]].

### Terminology defined at first use

- Interface: a network connection such as `eth0` or `en0` through which packets pass.
- Promiscuous mode: an interface setting that accepts all frames on the segment, not only frames addressed to the host.
- BPF (Berkeley Packet Filter): the syntax used to select packets at capture time.
- PCAP (Packet Capture): the standard file format for saved packets.
- Snap length: the maximum number of bytes captured from each packet, set with `-s`.
- Link type: the data-link technology recorded in the capture header, such as Ethernet.

### A simple example

An analyst on an isolated laboratory network starts tcpdump on the sensor interface with a filter for port 53, which is the standard port for DNS (Domain Name System). The tool writes matching packets to a file. After the exercise the analyst stops the process, hashes the file, and opens a working copy in Wireshark to read the DNS queries. The original file is stored read-only.

## 2. Technical internals

### Architecture and data path

tcpdump sits above libpcap and below the file system. The data path is short.

```mermaid
flowchart TD
  A["Network interface"] --> B["libpcap packet source"]
  B --> C["BPF capture filter"]
  C --> D["Optional snap length truncation"]
  D --> E["Printer or PCAP writer"]
  E --> F["Terminal text or capture file"]
```

The diagram shows that packets arrive from the interface through libpcap. The BPF filter is applied early, before any output is produced. The snap length can truncate each packet to a chosen number of bytes. The final stage either prints a summary line or writes a PCAP file. Placing the filter early is what makes tcpdump efficient, but it is also why a bad filter destroys evidence at collection time.

### Berkeley Packet Filter syntax

BPF expressions combine qualifiers and primitives. Qualifiers specify direction (`src`, `dst`), protocol (`ip`, `ip6`, `tcp`, `udp`, `icmp`, `arp`), and type (`host`, `net`, `port`, `portrange`). Primitives are combined with `and`, `or`, and `not`, and grouped with parentheses.

Examples include `host 192.0.2.10`, `src net 198.51.100.0/24`, `tcp port 443`, `udp and port 53`, and `icmp`. The addresses used here come from RFC (Request for Comments) 5737, which reserves them for documentation. They are safe to use in teaching material because they cannot route on the public internet.

BPF is evaluated on raw packet bytes, not on decoded fields. It can test addresses, ports, flags, and packet length. It cannot match on an application value such as a DNS name. Analysts who need field-level selection must capture broadly and filter later with Wireshark or TShark.

The table below gives common BPF primitives and their forensic meaning.

| Primitive | Selects | Forensic use |
|---|---|---|
| `host 192.0.2.10` | Packets to or from one address | Isolating a suspect host |
| `src net 198.51.100.0/24` | Packets from one network | Separating inbound from outbound traffic |
| `tcp port 443` | TCP traffic on the HTTPS port | Finding encrypted web sessions |
| `udp port 53` | UDP traffic on the DNS port | Finding name resolution traffic |
| `icmp` | All ICMP packets | Finding reachability probes and errors |
| `tcp[tcpflags] & tcp-syn != 0` | Packets with the SYN flag set | Finding connection attempts |

The last expression uses a byte offset test and is valid BPF, but it is easy to mistype. An analyst should verify any complex filter against a known capture before relying on it for acquisition.

### Snap length and truncation

By default many tcpdump builds capture only the first 96 bytes of each packet. This is enough for headers but not for payloads. The `-s 0` flag requests the full packet, and modern builds treat it as a request for the maximum available length. In forensics a truncated capture can hide the very payload that matters. The analyst must set the snap length deliberately and record it in the acquisition notes.

### Output and file formats

tcpdump writes classic PCAP files. It does not write PCAPNG (PCAP Next Generation), so metadata such as interface descriptions and comments are not stored in the file. Those details must be recorded separately in the case notes. PCAP and PCAPNG are compared in [[PCAP-and-PCAPNG]].

Text output is one line per packet by default. The line shows a timestamp, source and destination with port or protocol, and flags or sequence numbers for TCP (Transmission Control Protocol). Verbosity flags `-v`, `-vv`, and `-vvv` add more decoded fields. The `-A` flag prints the payload as ASCII (American Standard Code for Information Interchange) text and `-X` prints hexadecimal and ASCII together.

## 3. Forensic analysis

### Observable evidence

tcpdump provides the same basic observations as any capture tool: addresses, ports, timestamps, protocol identifiers, TCP flags, sequence numbers, and payload bytes when the snap length allows. It also reports the link type and the capture length, which help assess completeness.

A line showing `Flags [S]` is an observation that the synchronise flag was set. Interpreting it as the start of a connection is a step that follows. Attributing it to a person requires separate evidence. This separation is a core rule in [[Digital-Evidence]].

### Artifact creation and storage location

The principal artifact is the PCAP file written with `-w`. The tool also writes nothing else to the evidence by default. Any text printed to the terminal can be redirected into a file, which becomes a derived artifact. The analyst must choose the output directory explicitly so that derived files never mix with the original capture.

File rotation is possible with `-C`, which starts a new file at a size limit, and `-W`, which limits the number of files. Rotating captures must be logged as separate evidence items with their own hashes. Related handling rules appear in [[Evidence-Identification-CoC]].

Rotation has an important forensic consequence. When the file limit is reached, tcpdump closes the current file and opens the next one. A session that spans the boundary is split across two evidence items. The analyst must record the boundary time and keep both files together in the manifest. Reassembling a stream across the boundary is possible in Wireshark only if both files are loaded as a merged capture. Failing to document the split can make a continuous session appear to be two unrelated events.

Another artifact consideration is the capture host itself. Running tcpdump changes the host under examination by loading a kernel packet filter and opening a socket. On a live system this is a small but real change. Where the host is itself evidence, the investigator should acquire memory and logs before starting a capture, following the order of volatility described in [[Order-of-Volatility]].

### Recovery method

To recover evidence from a file, the analyst reads it with `-r` and applies a BPF filter, then writes matching packets to a new derived file with `-w`. For example, selecting one host from a larger capture creates a smaller working set. The analyst hashes the derived file and records the command used.

### Supported and unsupported conclusions

tcpdump can support statements about packets that crossed the observation point during the capture window and matched the filter. It cannot show packets excluded by the filter or truncated by the snap length. It cannot prove which process sent a packet. It cannot read encrypted payloads. These limits must be stated whenever tcpdump output is used as evidence.

### Alternative explanations

A flood of ARP (Address Resolution Protocol) replies may indicate spoofing, a duplicated address, or a network loop. A burst of TCP resets may indicate a scan, a refusal, or a failed health check. tcpdump shows the packets. The analyst must gather host evidence and network topology to decide between explanations. [[ARP-Analysis]] and [[Network-Anomaly-Detection]] develop these patterns further.

### Reliability and correlation

Reliability depends on three factors: the capture point, the filter, and the snap length. A capture on a switched port may miss traffic to other hosts. A filter may exclude relevant protocols. A short snap length may cut off payloads. Correlation with logs uses address, port, and time keys. Before merging, timestamps must be normalised to a single timezone, as explained in [[Timezones]].

## 4. Practical implementation

### Installation

tcpdump is present on most Linux and BSD systems and can be installed from the package manager. On Ubuntu or Debian:

```bash
sudo apt-get update
sudo apt-get install tcpdump
```

On macOS it is included with the operating system. On Windows it is not native; analysts use a compatible alternative or run it inside a Linux virtual machine. Capturing live traffic requires root or administrator privileges. Reading a saved file does not. All commands below are illustrative and labelled `NOT_TESTED` because they were not executed in this environment.

### Command syntax and options

The general form is:

```text
tcpdump [options] [BPF filter expression]
```

Important options include:

- `-i INTERFACE`: choose the interface to capture from, or `any` for all interfaces.
- `-w FILE`: write packets to a PCAP file instead of printing them.
- `-r FILE`: read packets from a PCAP file.
- `-f FILTER`: this flag is not a tcpdump filter flag; BPF filters are given as trailing arguments. Do not assume it exists.
- `-nn`: do not resolve host names or port names, which keeps output numeric and passive.
- `-s LENGTH`: set the snap length; use `-s 0` for full packets.
- `-c COUNT`: stop after COUNT packets.
- `-v`, `-vv`, `-vvv`: increase verbosity.
- `-A`: print payload as ASCII text.
- `-X`: print payload in hexadecimal and ASCII.
- `-Z USER`: drop privileges to USER after opening the capture socket.
- `-C SIZE`: rotate output files at SIZE megabytes.
- `-W COUNT`: limit the number of rotated files.

### Example 1: acquire a full-packet capture

```bash
sudo tcpdump -i eth0 -nn -s 0 -w evidence/net-20261127-1000.pcap
```

Purpose: capture all packets on interface `eth0` with full payloads into a file. Privileges: root is required to open the capture socket. Syntax: `-i` selects the interface, `-nn` avoids name resolution, `-s 0` requests full packets, and `-w` writes the file. Expected output: a startup line naming the interface and link type, followed by periodic packet counts when the process is stopped. Interpretation: the file is original evidence and must be hashed immediately. Errors: "no suitable device found" means the interface name is wrong; "permission denied" means privileges are missing. Limitations: the capture is unlimited in time, so it must be stopped deliberately. Forensic relevance: this is an acquisition step, so every detail must be logged.

### Example 2: read and filter a saved capture

```bash
tcpdump -nn -r evidence/net-20261127-1000.pcap "tcp port 443" -w derived/https-only.pcap
```

Purpose: extract TCP traffic on port 443 into a derived file. No privileges are needed because the tool reads a file. Expected output: no terminal text on success. Interpretation: the new file contains only packets that matched the filter. Errors: an empty output file means no packets matched. Limitations: BPF cannot match on application fields, so this selects by port only. Forensic relevance: the derived file must be hashed and logged.

### Example 3: quick textual triage

```bash
tcpdump -nn -tttt -r evidence/net-20261127-1000.pcap "icmp or arp" -c 50
```

Purpose: print the first fifty Internet Control Message Protocol (ICMP) or ARP packets with full timestamps. The `-tttt` flag prints a readable timestamp with year. Expected output: up to fifty summary lines. Interpretation: this is a triage view, not a complete record. Limitations: `-c` stops early, so the result is a sample. Forensic relevance: use it to decide where to focus deeper analysis in Wireshark.

### Example 4: print payload text

```bash
tcpdump -nn -A -s 0 -r evidence/net-20261127-1000.pcap "tcp port 80"
```

Purpose: print clear-text HTTP (Hypertext Transfer Protocol) payloads on port 80. Expected output: packet summary lines followed by printable text. Interpretation: readable request lines are observations. Limitations: encrypted traffic produces unreadable bytes, and `-s 0` is required to see payloads. Forensic relevance: useful for a quick check, but full reconstruction belongs in [[Wireshark]].

### Workflow summary

1. Confirm the interface and link type with `tcpdump -D`.
2. Decide the filter and snap length before capturing, because neither can be corrected later.
3. Capture to a new file with `-w` and full snap length.
4. Stop cleanly, hash the file, and store it read-only.
5. Work on a copy and use `-r` for all examination.
6. Record every command with its version in the case notes.

## 5. Advanced techniques

### Automation and sensors

tcpdump is often run as a service on a sensor. A wrapper script can start it with fixed options, rotate files with `-C`, and stop at a scheduled time. The `-Z` flag drops privileges after the socket is opened, which reduces the impact of a flaw in the tool. Any automated capture must record the start and stop times and the exact command line.

### Timelines and correlation

Timestamps printed with `-tttt` can be merged with log timestamps after conversion to UTC (Coordinated Universal Time). Use the epoch form `-tt` when importing into a script. Cross-source keys are address, port, and time. [[Network-Timeline-Analysis]] explains how to build the combined view.

### Large captures and performance

For long captures, filter narrowly and rotate files. Avoid printing to the terminal, because text output is far slower than writing a file. For analysis of very large files, use statistics tools first and carve a smaller window with [[TShark]] before opening it in a graphical tool.

### Encrypted traffic and limits

tcpdump shows the handshake metadata of TLS (Transport Layer Security) connections but not the encrypted content. It cannot decrypt sessions. Server name indication may be visible in a full-packet capture, but tcpdump's summary lines do not decode that field. Use Wireshark for field-level inspection of encrypted metadata.

### Anti-forensic indicators

An attacker may fragment packets or use uncommon ports to defeat simple filters. A BPF filter that selects only standard ports will miss such traffic. The analyst should capture broadly when the incident is not yet scoped and filter narrowly only when the question is known. This trade-off is discussed in [[Full-Packet-Capture]].

A second evasion concern is the observation point. A capture on an endpoint sees only that endpoint's traffic. A capture on a span port may see traffic for a whole segment but can drop packets under load. A capture on a gateway sees routed traffic but not traffic between hosts on the same local network. tcpdump reports dropped packets in its exit summary, and that number should be recorded. A nonzero drop count weakens any claim that the capture is complete.

Finally, tcpdump lacks the metadata richness of PCAPNG. Interface descriptions, timezones, and per-interface statistics are not stored in the file. The analyst must record them in the acquisition log and keep that log with the evidence. Without those records, a reviewer cannot interpret timestamps or know which interface produced the file.

> [!warning]+ Collection warning
>
> BPF filters and snap length act at collection time. Packets excluded or truncated cannot be recovered later. For evidence captures use a broad filter and a full snap length, then filter on working copies.

## References

- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project. Current documentation. Accessed 2026-11-27.
- [tcpdump official site](https://www.tcpdump.org/) — tcpdump project. Accessed 2026-11-27.
- [pcap man page](https://www.tcpdump.org/manpages/pcap.3pcap.html) — tcpdump project. Accessed 2026-11-27.
- [BPF syntax documentation](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump project. Accessed 2026-11-27.
- [Wireshark PCAP file format](https://wiki.wireshark.org/Development/LibpcapFileFormat) — Wireshark community. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
