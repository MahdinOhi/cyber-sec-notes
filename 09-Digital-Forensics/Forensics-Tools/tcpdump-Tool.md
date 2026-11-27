---
title: tcpdump Tool
aliases:
  - tcpdump
tags:
  - digital-forensics
  - forensics-tools
  - network-forensics
  - packet-capture
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Tools
difficulty: intermediate
---

# tcpdump Tool

> [!info]+ Key idea
>
> tcpdump is a current, widely available command-line packet capture and analysis tool built on libpcap. It writes PCAP files, applies Berkeley Packet Filter expressions, and prints compact packet summaries for fast triage.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Capture requires authorization
>
> Capturing network traffic can collect sensitive data. Capture only on authorized networks and systems. Preserve the original PCAP, hash it, and analyze a working copy.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

tcpdump is a packet analyzer that runs from the command line. It captures packets from an interface or reads a saved PCAP file. It prints one summary line per packet using Berkeley Packet Filter expressions to select traffic.

tcpdump is current and maintained by the tcpdump community. It is not a historical tool, although it is one of the oldest network tools still in common use.

### Purpose and why it exists

tcpdump exists to capture and inspect traffic quickly with minimal dependencies. It is often the first tool available on a Linux system during incident response. It is also used to produce PCAP files that other tools analyze.

Typical uses include:

- Capturing traffic to a PCAP file.
- Applying a capture filter to limit collected data.
- Reading and summarizing an existing capture.
- Printing packet payloads in hexadecimal or ASCII.
- Rotating capture files by size.

### Importance in cybersecurity

tcpdump is a building block of network forensics. It is scriptable, predictable, and available on many systems. Its filters are shared with other libpcap tools, so learning them supports work with [[Wireshark-Tool]] and [[TShark-Tool]].

### Supported operating systems

tcpdump runs on Linux, macOS, BSD, and many Unix-like systems. Windows versions exist through ports and compatibility layers, but libpcap-based Unix systems are the primary environment.

### Supported evidence formats

tcpdump writes and reads PCAP files. It can read some other formats through libpcap support. PCAPNG support is limited compared with Wireshark. For PCAPNG workflows, use [[TShark-Tool]] or [[Wireshark-Tool]].

### Current status and licensing

tcpdump is maintained and current. It is free software under an open-source license. The official site and manual page are authoritative.

### Key terminology

- Interface: a network device from which packets are read.
- Berkeley Packet Filter: a syntax for selecting packets before capture.
- Snap length: the number of bytes captured from each packet.
- PCAP: the classic packet capture file format.
- Promiscuous mode: a mode that captures traffic not addressed to the host.
- Rotation: splitting a capture into multiple files by size or count.

---

## 2. Technical internals: architecture and data structures

### Capture architecture

tcpdump opens a network interface through libpcap. It compiles the capture filter into a BPF program that runs in the kernel or capture subsystem. Matching packets are copied to user space and written to standard output or a PCAP file.

```mermaid
flowchart TD
  A["Network interface"] --> B["libpcap capture handle"]
  B --> C["BPF capture filter"]
  C --> D{"Packet matches"}
  D -->|No| B
  D -->|Yes| E["Apply snap length"]
  E --> F{"Output mode"}
  F -->|print| G["Summary line"]
  F -->|file| H["PCAP writer with rotation"]
  G --> I["Case output directory"]
  H --> I
```

The diagram shows that filtering occurs before output. Snap length limits how much of each packet is stored. Rotation splits large captures into manageable files.

### Berkeley Packet Filters

A BPF expression can select traffic by host, network, port, protocol, and direction. Examples include `host 10.0.0.1`, `port 53`, `tcp port 443`, and `src net 192.168.0.0/16`. Filters use Boolean operators `and`, `or`, and `not`.

### PCAP writing

When `-w` is used, tcpdump writes raw packet records to a PCAP file. Print options such as `-A` and `-X` do not apply to the file content. The file contains the captured bytes and timestamps.

### Timestamps

tcpdump records timestamps from the capturing host. Options such as `-tttt` print readable times and `-j` sets precision where supported. Clock accuracy affects forensic interpretation.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

tcpdump produces packet summary lines or PCAP files. A summary line shows timestamp, protocol, source, destination, and protocol-specific details. The PCAP file is the primary evidence; printed summaries are derived output.

### Recovery mechanisms

tcpdump does not reassemble sessions or carve files. It provides the capture that other tools analyze. For reassembly use [[Wireshark-Tool]] or [[NetworkMiner-Tool]].

### Supported conclusions

Reasonable conclusions include:

- A packet with given addresses and ports was captured at a recorded time.
- A capture contains a given number of packets matching a filter.
- A DNS query or response appeared in the capture.

### Unsupported conclusions

tcpdump output alone does not prove:

- Who sent a packet.
- That the capture includes all relevant traffic.
- That a timestamp reflects a user action time.
- That a source address belongs to a specific device without context.

### Alternative explanations and reliability

Promiscuous capture on a switched network may see only broadcast and directed traffic. Capture filters can exclude relevant packets. Timestamps depend on host clock settings. State alternatives.

### Correlation

Correlate captured addresses with logs in `08-Log-Analysis/`. Compare PCAP contents with [[Zeek-Tool]] logs and [[Suricata-Tool]] alerts. Use [[TShark-Tool]] for structured field extraction.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install tcpdump from the system package manager.
2. Confirm libpcap is present.
3. Grant capture privileges through root or a configured capability.
4. Confirm the version with `tcpdump --version`.
5. Prepare a case directory for output files.

### Interface

tcpdump is command-line only. It prints to standard output unless `-w` is used. It stops on interrupt or when a count or rotation limit is reached.

### Command-line options

| Option | Purpose |
|---|---|
| `-i <iface>` | Select the capture interface |
| `-w <file>` | Write packets to a PCAP file |
| `-r <file>` | Read packets from a PCAP file |
| `-c <count>` | Stop after a number of packets |
| `-n` | Do not resolve names |
| `-nn` | Do not resolve names or ports |
| `-X` | Print payload in hexadecimal and ASCII |
| `-A` | Print payload in ASCII |
| `-s <len>` | Set snap length |
| `-C <size>` | Rotate files by size in millions of bytes |
| `-W <count>` | Limit the number of rotated files |
| `-Z <user>` | Drop privileges to a user after opening the interface |
| `-K` | Do not verify checksums |
| `-v`, `-vv` | Increase verbosity |
| `-tttt` | Print absolute timestamps |

Confirm options with the installed manual page.

### Practical example: capturing DNS traffic

Objective: capture DNS packets to a PCAP file with rotation and no name resolution.

Prerequisites: tcpdump installed, capture privileges, and an authorized interface.

```bash
# Purpose: record the installed tcpdump version.
tcpdump --version

# Purpose: capture DNS traffic with rotation and privilege drop.
# Syntax: tcpdump -i <iface> -n -s 0 -C 10 -W 5 -w <prefix> <filter>
# -s 0 captures full packets; -C rotates at 10 MB; -W keeps five files.
sudo tcpdump -i eth0 -n -s 0 -C 10 -W 5 -Z "$USER" -w /cases/case001/dns port 53

# Purpose: read the first capture file back.
tcpdump -nn -r /cases/case001/dns0
```

The first command records the version. The second captures DNS traffic with rotation. The third reads back one rotated file. Name resolution is disabled for reproducibility.

#### Example input

An authorized Linux host with interface `eth0`, a case directory, and permission to run tcpdump with elevated privileges.

#### Expected output (illustrative, NOT_TESTED)

```text
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
09:12:33.123456 IP 10.0.0.5.54321 > 10.0.0.1.53: UDP, length 32
09:12:33.124987 IP 10.0.0.1.53 > 10.0.0.5.54321: UDP, length 48
```

The addresses and timestamps are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: two DNS-related UDP packets were printed. Interpretation: DNS traffic was observed on the interface. Unsupported conclusion: a specific user initiated the query.

#### Common errors

- "No suitable interface": the interface name is wrong or unavailable.
- Permission denied: capture privileges are missing.
- "truncated dumps": snap length was too small; use `-s 0`.
- Empty output: the filter excludes all traffic or the interface is wrong.

#### Troubleshooting

List interfaces with the system's interface listing command. Confirm privileges. Use a simple filter such as `ip` to verify capture works. Hash the PCAP files after capture.

---

## 5. Advanced usage: rotation, filters, and correlation

### Capture filters for triage

Use specific filters to reduce data volume. Examples include `tcp port 443`, `host <address>`, `icmp`, and combinations with `and` and `not`. Document the exact filter used because it defines what the capture can prove.

### Rotation and long captures

Rotation with `-C` and `-W` limits disk use. Each file must be hashed and recorded. Rotation can split a conversation across files, so analysis tools may need all segments.

### Privilege dropping

The `-Z` option drops privileges after the capture handle opens. This reduces the risk of running the rest of the process as root. Use it where supported.

### Cross-source correlation

Load tcpdump PCAP files into [[Wireshark-Tool]] for detailed inspection. Use [[Zeek-Tool]] for structured logs and [[Suricata-Tool]] for alerts. Correlate with logs in `08-Log-Analysis/`.

### Anti-forensic indicators

Unexpected gaps or missing sessions can result from capture loss or filtering. Benign explanations exist. State alternatives and record capture settings.

---

## Evidence-integrity considerations

- Capture only under authorization and document the interface, filter, snap length, and clock source.
- Preserve original PCAP files and analyze working copies.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Hash every rotated file.
- Keep capture files, derived summaries, and reports separate.
- A matching hash supports integrity. It does not establish authenticity or complete capture.
- Do not claim that a source address identifies a person without supporting context.

---

## Limitations

- Limited reassembly and application-layer analysis.
- PCAPNG support is limited.
- Capture can miss traffic on switched networks.
- Text output is compact but lacks protocol depth.
- Encryption hides payload content.
- Attribution depends on external context.

---

## Tool selection and comparative context

tcpdump is a lightweight capture and summary tool. It is not a full analyzer. Selection depends on where the work happens and how much protocol detail is needed.

| Need | Better fit | Reason |
|---|---|---|
| Quick capture on a Unix host | tcpdump | Available and scriptable |
| Detailed graphical analysis | [[Wireshark-Tool]] | Rich protocol views |
| Structured field extraction | [[TShark-Tool]] | Field-oriented output |
| Structured event logs | [[Zeek-Tool]] | High-level connection records |
| Signature alerts | [[Suricata-Tool]] | Rule-based detection |

tcpdump is strongest when an examiner needs a capture quickly on a system with minimal installed software. Its BPF filters are shared with other libpcap tools, so filter knowledge transfers. The main cost is limited protocol depth.

Licensing is not a constraint. tcpdump is free software. Capture privileges are the practical gate.

A common mistake is capturing with a small snap length and later expecting full payloads. Snap length decides how many bytes per packet are stored. It cannot be increased after the fact.

Another mistake is leaving name resolution on. Resolved names can come from the analyst's environment. Use `-n` or `-nn` for evidence work.

---

## Additional worked example: capturing and rotating a long session

Objective: capture traffic to rotated files over a longer observation window.

Prerequisites: tcpdump installed, capture privileges, and an authorized interface.

```bash
# Purpose: capture HTTP traffic with rotation and privilege drop.
# -C rotates at 10 MB and -W keeps five files.
sudo tcpdump -i eth0 -n -nn -s 0 -C 10 -W 5 -Z "$USER" \
  -w /cases/case001/http port 80

# Purpose: list the rotated capture files.
ls -lh /cases/case001/http*

# Purpose: hash every rotated file for the evidence record.
sha256sum /cases/case001/http* > /cases/case001/http_hashes.txt
```

The first command captures with rotation. The second lists files. The third hashes them. Each rotated file is a separate evidence item with its own hash.

#### Example input

An authorized Linux host with interface `eth0` and a case directory on a volume with enough space.

#### Expected output (illustrative, NOT_TESTED)

```text
-rw-r--r-- 1 analyst staff 10485760 Nov 27 09:20 http0
-rw-r--r-- 1 analyst staff 10485760 Nov 27 09:23 http1
-rw-r--r-- 1 analyst staff  3210448 Nov 27 09:24 http2
```

These sizes are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: three rotated files exist and were hashed. Interpretation: the capture set is recorded. Unsupported conclusion: the capture contains all HTTP traffic in the window. Rotation does not guarantee completeness.

#### Error handling

If rotation stops early, check free space and the `-W` limit. If a conversation spans two files, analysis tools may need all segments loaded together. Record filenames in order.

---

## Reporting and documentation checklist

Record the following for each tcpdump capture.

- The interface and host identity.
- The collector, date, time, and timezone.
- The capture filter expression.
- The snap length and whether it was full.
- Whether promiscuous mode was used.
- The rotation settings and all filenames.
- The hash of every capture file.
- Privilege handling such as `-Z`.
- Any capture errors and their times.
- The analysis tool that will consume the capture.

This record defines what the capture can and cannot prove.

---

## Common workflow sequence

A tcpdump workflow follows a fixed order. Confirm authorization. Choose the interface. Define the capture filter. Check free space. Start capture with full snap length. Stop deliberately. Hash all files. Document settings. Hand the capture to an analyzer.

Capture filters define scope. A narrow filter may exclude the very traffic that later becomes relevant. When the question is broad, capture more and filter during analysis instead.

---

## Extended discussion: capture filters and their consequences

A capture filter is a decision made before evidence exists. It cannot be undone. This makes filter design one of the most consequential choices in network acquisition.

Berkeley Packet Filter syntax is compact and expressive. A filter can select by host, network, port, protocol, and direction. Operators such as `and`, `or`, and `not` combine conditions. The expression is compiled into a program that the capture subsystem applies to each packet before it reaches user space.

The benefit is efficiency. On a busy link, a narrow filter greatly reduces the amount of data written to disk. The cost is scope. If the filter excludes a protocol that later becomes important, no amount of analysis can recover it. An examiner must choose between a broad capture that is expensive to store and a narrow capture that may miss relevant traffic.

There is no universally correct choice. For a focused question, such as DNS resolution for a specific domain, a narrow filter is defensible if the scope is recorded. For an incident with an unknown scope, a broad capture is safer. When storage is limited, a broad capture with a short duration is often better than a narrow capture over a long duration.

Snap length is a second irreversible decision. It limits how many bytes of each packet are stored. A small snap length preserves headers but loses payload. For forensic work, full packet capture with `-s 0` is usually appropriate when storage allows. If a limited snap length was used, the report must say that payload analysis was constrained.

Promiscuous mode is a third decision. It asks the interface to accept frames not addressed to the host. On a switched network, this still does not reveal all traffic. It requires a hub, a tap, or a configured monitoring port to see traffic between other hosts. Assuming otherwise leads to incorrect statements about completeness.

Rotation affects analysis in a subtler way. Splitting a capture into files can separate the two directions of a conversation. An analyzer may need all files loaded together to reassemble a session. Record the rotation order and keep every file.

Finally, preserve the exact filter string in the acquisition record. A filter is part of the method. Without it, a later examiner cannot say what the capture was intended to include.

---

Printed summaries are not a substitute for the capture. A line of text cannot show the bytes that produced it, and it omits most protocol detail. For casework, write a PCAP with `-w` and use printed output only for quick checks. If a summary line is cited in a report, cite the corresponding packet in the capture as well.

Privilege handling deserves attention. Running tcpdump as root gives it broad access. Use `-Z` where supported to drop privileges after the capture handle opens. Record the account used and any privilege changes in the acquisition log. Never run a capture on an unauthorized interface.

Name resolution is another source of drift. A resolved hostname in printed output may come from the analyst's DNS server rather than from the traffic. Use `-n` or `-nn` consistently. If a name is useful as a lead, verify it separately and label it as a lead.

---

A capture is a point observation. Traffic that crosses the interface before the tool starts or after it stops is not recorded. Record the start and stop times in the acquisition log, and state them in the report. This makes the limits of the observation explicit.

---

## Related notes

- [[Wireshark-Tool]] — graphical analysis of captured PCAP files.
- [[TShark-Tool]] — structured field extraction from PCAP.
- [[Zeek-Tool]] — structured network event logs.
- [[Suricata-Tool]] — signature-based alerts.
- [[Packet-Capture]] — capture principles.
- [[Evidence-Integrity]] — governing rules for capture files.

For topics outside this domain, use path text: `01-Networking-Fundamentals/`, `03-Network-Security/`, `05-Linux-and-Ethical-Hacking-Tools/`.

---

## References

- [tcpdump](https://www.tcpdump.org/) — tcpdump community. Accessed 2026-11-27.
- [tcpdump manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump community. Accessed 2026-11-27.
- [Wireshark](https://www.wireshark.org/) — Wireshark Foundation and community. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
