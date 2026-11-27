---
title: Wireshark
aliases:
  - Wireshark GUI Analysis
tags:
  - digital-forensics
  - network-forensics
  - tool
  - packet-analysis
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Wireshark

> [!info]+ Key idea
>
> Wireshark is a graphical packet analyzer that reads captured network traffic and shows the contents of each protocol layer. In forensics it is used on verified working copies of captures to observe packets, follow sessions, and extract metadata without altering the original evidence.

## 1. Fundamentals

### Definition and purpose

Wireshark is a network protocol analyzer, a tool that captures and inspects the individual frames (units of data sent on a network link) moving across a network. It decodes each frame and displays the fields of every protocol layer in a structured tree. Analysts use it to understand protocol behaviour, diagnose network faults, and investigate security incidents.

The tool began in 1998 under the name Ethereal. The project was renamed Wireshark in 2006 after a trademark dispute. The name change is why older tutorials and scripts still refer to Ethereal. The current application is maintained by the Wireshark Foundation and released under the GNU General Public License version 2 or later, a free and open-source licence.

In digital forensics the purpose is narrower than general network troubleshooting. The investigator works with a capture file that was acquired earlier, hashes that file, and opens a verified working copy in Wireshark. The tool then becomes a viewer and decoder. It does not decide what the traffic means. The analyst forms conclusions from what is displayed and records them separately. This separation is the same principle used across [[Digital-Evidence]] and [[Forensic-Examination-vs-Analysis]].

### Why the tool exists

Networks were designed to move data, not to explain themselves. When a connection fails or an attacker sends unexpected traffic, the only reliable record is the bits on the wire. A protocol analyzer reconstructs the story from those bits. Without such a tool an investigator would have to decode raw hexadecimal bytes by hand, which is slow and error prone.

Wireshark also standardises the vocabulary of analysis. Its display filters (a query language that selects packets matching conditions) and its protocol tree give investigators a shared way to describe evidence. A finding such as "the SYN (synchronise) flag was set without a matching ACK (acknowledgement)" can be reproduced by another analyst using the same tool.

### Terminology defined at first use

- Frame: the unit of data at the data-link layer, such as an Ethernet frame.
- Packet: a unit of data at the network layer, usually an IP (Internet Protocol) packet.
- Segment: a unit of data at the transport layer, usually part of a TCP (Transmission Control Protocol) stream.
- Dissector: a Wireshark component that interprets one protocol and turns bytes into named fields.
- Capture filter: a rule applied while capturing, using the Berkeley Packet Filter (BPF) syntax, that decides which packets are stored.
- Display filter: a rule applied after capture that hides packets from view without changing the file.
- PCAP (Packet Capture): the classic capture file format. PCAPNG (PCAP Next Generation) is its successor with richer metadata. Both are described in [[PCAP-and-PCAPNG]].

### A simple example

An analyst receives a PCAP file from a prepared laboratory exercise. They open it, type `dns` in the display filter box, and see only Domain Name System (DNS) packets. They select one query and read the queried hostname in the protocol tree. They then type `tcp.stream eq 3` and choose Follow TCP Stream to read the text of one conversation. Every step reads the working copy. The original evidence file stays untouched on read-only media.

## 2. Technical internals

### Architecture and components

Wireshark is a layered application. Understanding the layers helps an analyst predict what the tool can and cannot show.

```mermaid
flowchart TD
  A["Capture file on disk"] --> B["File reader and format detector"]
  B --> C["Frame dissector"]
  C --> D["Protocol dissectors"]
  D --> E["Protocol tree"]
  E --> F["Display filter engine"]
  F --> G["Packet list, detail and byte panes"]
  D --> H["Follow Stream and export functions"]
```

The diagram shows the read path. A capture file is opened by a file reader that detects whether it is PCAP or PCAPNG. A frame dissector identifies the link-layer type, for example Ethernet. Protocol dissectors then parse each higher layer in order. The results are stored in a protocol tree that feeds the three main panes: the packet list, the packet detail view, and the raw byte view. Display filters operate on the decoded fields. Export functions such as Follow TCP Stream read the same tree.

### Capture engine and libpcap

When Wireshark captures live traffic it uses libpcap (or Npcap on Windows, WinPcap on older systems) to access the network interface in promiscuous mode (a mode where the interface accepts all frames, not only those addressed to it). The capture engine timestamps each frame and writes it to a temporary file. On a switched network promiscuous mode alone does not reveal traffic between other hosts. A test access port (TAP), a span port, or a network tap is required. This limitation is a core topic in [[Packet-Capture]].

For forensic work the live capture engine is less important than the offline reader. The analyst should prefer offline analysis of an acquired capture so that the examination is repeatable and the evidence is not exposed to the investigator's own traffic.

### Dissectors and the protocol tree

A dissector is a parser for one protocol. Wireshark ships with hundreds of dissectors covering common and uncommon protocols. Each dissector registers the field names it can produce. Fields are addressed internally by names such as `ip.src` or `dns.qry.name`. This naming scheme is what display filters use.

Dissection is best effort. If a packet is malformed, truncated, or encrypted, the dissector may stop early or show a "malformed packet" label. That label is an observation about the bytes, not proof of an attack. Analysts must confirm with the raw byte pane and with other evidence.

### File formats and metadata

Wireshark reads PCAP and PCAPNG. PCAP stores a global header followed by per-packet headers and raw frame bytes. It records a timestamp, a captured length, and an original length for each frame. PCAPNG stores data in blocks and can hold interface descriptions, comments, name resolution information, and multiple interfaces in one file. Section 3 covers why these differences matter to evidence handling.

### Display filter engine

Display filters are expressions evaluated against decoded fields. They support comparison operators (`==`, `!=`, `>`, `<`), logical operators (`and`, `or`, `not`), membership (`in`), and the contains and matches operators. A filter expression does not modify the file. It only changes what is shown. This is a key forensic advantage: filtering is non-destructive and repeatable. Capture filters, by contrast, are destructive at acquisition time because packets excluded by them are never stored.

## 3. Forensic analysis

### Observable evidence

Wireshark exposes several classes of observable evidence:

- Addresses and ports: source and destination IP addresses, MAC (Media Access Control) addresses, and transport ports.
- Timing: frame arrival timestamps and the gaps between related frames.
- Protocol behaviour: handshakes, retransmissions, duplicate acknowledgements, reset packets.
- Application metadata: DNS names, HTTP (Hypertext Transfer Protocol) methods, host headers, user agents, TLS (Transport Layer Security) certificate subjects.
- Payload text: clear-text protocol content such as unencrypted HTTP request lines.

Each of these is an observation. The analyst records it before interpreting it. This mirrors the rule in [[Digital-Evidence]] that observation, interpretation, and assumption stay separate.

### Artifact creation and storage location

Wireshark itself creates few artifacts on the evidence. When it opens a file read-only it does not change the capture. It may write a state file, a preferences file, or a recent-files list in the user profile, and it may write temporary files while rendering. None of these are part of the evidence. Derived artifacts include exported object files, Follow Stream text saved to disk, and filtered capture files written with File > Export Specified Packets. All derived artifacts must be stored in a separate working directory and hashed.

### Recovery method

To recover a session, the analyst identifies a stream, applies `tcp.stream eq N`, and uses Follow TCP Stream. To recover a transferred file, the analyst uses File > Export Objects and selects the protocol, for example HTTP. Both operations read the working copy and write derived output elsewhere. The original capture is never rewritten.

### Supported and unsupported conclusions

A capture can support statements about what crossed the observation point during the capture window. It can show that a DNS query for a name occurred at a recorded time from a recorded address. It can show that a TCP connection was established, reset, or retransmitted.

A capture alone cannot prove who typed a command, which process generated the traffic, or what happened outside the capture window. It cannot attribute an IP address to a person without separate evidence such as a DHCP (Dynamic Host Configuration Protocol) lease log or an authentication record. NAT (Network Address Translation) further weakens attribution because many internal hosts may share one public address. These limits are expanded in [[Network-Forensic-Limitations]] and in [[Network-Evidence]].

### Alternative explanations and reliability

Every network artifact has more than one possible cause. A burst of reset packets may indicate a scan, a misconfigured service, or a load balancer closing idle connections. A long gap in a stream may indicate a network outage, a host sleeping, or the filtering of packets during acquisition. The analyst must list plausible alternatives and state which observations would distinguish them.

Reliability depends on the capture. If packets were dropped during acquisition, Wireshark may show "TCP previous segment not captured" warnings. If timestamps came from a host with a drifting clock, the sequence of events is reliable but the absolute times are not. Clock issues are covered in [[Clock-Synchronization]].

### Correlation

Wireshark is rarely the only source. An HTTP request in a capture can be correlated with a web server log in [[Web-Server-Logs]] and with a process list from memory in [[Network-Connection-Analysis]]. Correlation uses common keys: IP address, port, timestamp, and session identifier. When keys do not align, the analyst records the mismatch rather than forcing a match.

## 4. Practical implementation

### Installation

Wireshark runs on Windows, macOS, and Linux. On Ubuntu or Debian the package is available from the distribution repository.

```bash
sudo apt-get update
sudo apt-get install wireshark
```

On Windows, download the installer from the official site and install Npcap when prompted. On macOS, install the application bundle from the official site. Installation requires administrative privileges because packet capture needs access to network interfaces. For offline analysis only, no special driver is needed. All commands in this note are illustrative and labelled `NOT_TESTED` because they were not executed on a live host in this environment.

### Input formats

Wireshark reads PCAP and PCAPNG files directly. It can also read gzip-compressed captures on many builds. It can import from a live interface, from a pipe, and from some vendor-specific formats through plugins. Forensic workflows should use only acquired capture files, not live interfaces, to keep the examination repeatable.

### Core workflow

1. Hash the acquired capture and record the value in the evidence log.
2. Copy the capture to a working directory. Work only on the copy.
3. Open the working copy in Wireshark.
4. Read the frame count and time range from the status bar and the Capture File Information dialog.
5. Apply broad display filters to map the traffic before drilling into individual streams.
6. Follow streams and export derived objects into a separate directory.
7. Hash every derived artifact and record it.

### Filters and options

The display filter box is the main control. Common expressions include:

```text
ip.addr == 192.0.2.10
tcp.port == 443
dns
http.request
tcp.flags.reset == 1
tcp.stream eq 3
frame.time >= "2026-11-27 10:00:00"
```

The first expression selects all frames where either source or destination address matches the documentation address `192.0.2.10` (reserved for examples by RFC 5737). The second selects frames with a source or destination port of 443, the standard port for HTTPS (HTTP over TLS). The third selects all DNS protocol frames. The fourth selects HTTP request frames. The fifth selects TCP segments with the reset flag set. The sixth selects one TCP stream. The seventh selects frames after a stated local time, which assumes the capture timestamps are in that timezone.

Capture filters use BPF syntax and are entered in the Capture Options dialog before a live capture. Examples include `host 192.0.2.10`, `port 53`, and `tcp port 443`. Because capture filters decide what is stored, they must be used with care in forensic acquisition. A capture filter that excludes a protocol removes evidence permanently.

The two filter types are often confused. The table below states the practical differences that matter to an investigation.

| Property | Capture filter | Display filter |
|---|---|---|
| When it runs | During acquisition | During examination |
| Language | BPF syntax | Wireshark display filter language |
| Effect on file | Excluded packets are never stored | File is unchanged, view is reduced |
| Repeatable | No, excluded data is gone | Yes, filter can be reapplied |
| Forensic guidance | Avoid on evidence captures | Preferred for all analysis |

Time display is another practical control. Under View > Time Display Format the analyst can show absolute UTC (Coordinated Universal Time) timestamps, local time, or seconds since the previous frame. Relative time helps see gaps between packets. Absolute time helps correlate with logs. Whichever format is chosen, the analyst must record it in the notes, because the same capture can appear to show different clock times under different settings. This connects directly to [[Timestamp-Formats]] and to the timezone rules in [[Timezones]].

### Example session and expected output

An analyst opens `case01-working.pcapng`. The packet list shows columns for number, time, source, destination, protocol, length, and info. They apply `http.request` and see a short list of GET (retrieve) requests. They select one frame and read the HTTP host and user-agent fields in the detail pane. They right-click, choose Follow, then TCP Stream, and read the request and response text in a new window. They save the stream text to `derived/stream03.txt`. The exact frames and values depend entirely on the capture. No specific packet values are presented here because none were captured for this note. Any example output would be illustrative only.

### Common errors

- A "malformed packet" label means the dissector could not parse the bytes. Verify in the byte pane before calling it malicious.
- If no traffic appears in a live capture, check interface selection and capture permissions.
- If timestamps look wrong, check the timezone setting under View > Time Display Format and compare with an independent clock source.
- If Follow TCP Stream shows garbled text, the stream may be encrypted or use a non-text encoding. Do not assume corruption.

### Defensive and forensic relevance

Wireshark supports both defense and investigation. A defender uses it to verify that a firewall rule blocks the intended traffic. An investigator uses it to reconstruct a session from a prepared capture. In both cases the analyst must treat the file as evidence, work on a copy, and document every derived output. The chain-of-custody practices in [[Evidence-Integrity]] and [[Hash-Verification]] apply to captures just as they apply to disk images.

## 5. Advanced techniques

### Automation and scripting

Repetitive filtering is better handled by [[TShark]], the command-line counterpart that shares Wireshark's dissectors. Lua (a lightweight scripting language embedded in Wireshark) can add custom dissectors and taps. A tap is a script that receives decoded packets and writes summary data. Custom dissectors are useful for proprietary protocols but must be validated against known traffic before their output is trusted.

### Timelines and cross-source correlation

Wireshark can export packet timestamps as CSV (comma-separated values) through File > Export Packet Dissections. Those timestamps can be merged with file-system timestamps from [[Timeline-Reconstruction]] and with log timestamps from the Log-Analysis/ domain concepts such as [[Timestamp-Formats]]. Before merging, all timestamps must be converted to a single timezone and their clock sources assessed. This is the same discipline described in [[Timezones]].

### Encrypted evidence

Most modern web traffic uses TLS. Wireshark can display TLS handshake metadata such as cipher suites and certificate subjects, but it cannot read the encrypted application data without session keys. If keys are available from a controlled laboratory server, Wireshark can decrypt the stream using the SSL (Secure Sockets Layer) key log file setting. Outside a lab, analysts should expect metadata only. See [[Encrypted-Traffic-Analysis]] for the forensic limits.

### Large-scale processing

A full capture over days can reach terabytes. Opening it entirely in Wireshark is slow. Better practice is to filter at the command line with [[TShark]], to use flow records from [[Flow-Records]] for triage, and to carve out a smaller working capture around the time of interest. Wireshark's Capture File Information dialog reports the time range, which helps target the carve.

### Anti-forensic indicators

An attacker who knows traffic is recorded may fragment packets, use unusual ports, or pad traffic to defeat signature matching. Wireshark shows fragmentation through IP flags and fragment offsets. Unusual ports appear in the port fields. The analyst treats these as leads, not conclusions. [[DNS-Tunneling-Indicators]] and [[Network-Anomaly-Detection]] cover deeper analysis of these patterns.

### Limitations summary

Wireshark is a decoder and viewer. It does not validate the authenticity of a capture, prove who generated traffic, or recover data that was never captured. Its dissectors can misparse malformed or encrypted traffic. It shows what crossed one observation point within one time window. These limits must be stated in any finding written from its output.

> [!warning]+ Evidence handling rule
>
> Open only verified working copies in Wireshark. Hash the acquired capture before analysis and hash every exported object. A matching hash supports integrity but does not prove authenticity or correct acquisition by itself.

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Current documentation. Accessed 2026-11-27.
- [Wireshark Developer's Guide](https://www.wireshark.org/docs/wsdg_html_chunked/) — Wireshark Foundation. Current documentation. Accessed 2026-11-27.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Current documentation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Current documentation. Accessed 2026-11-27.
- [Wireshark Display Filters wiki](https://wiki.wireshark.org/DisplayFilters) — Wireshark community. Accessed 2026-11-27.
- [LibpcapFileFormat](https://wiki.wireshark.org/Development/LibpcapFileFormat) — Wireshark community. Accessed 2026-11-27.
- [pcapng specification repository](https://github.com/pcapng/pcapng) — pcapng working group. Accessed 2026-11-27.
- [Wireshark Downloads](https://www.wireshark.org/download.html) — Wireshark Foundation. Accessed 2026-11-27.
