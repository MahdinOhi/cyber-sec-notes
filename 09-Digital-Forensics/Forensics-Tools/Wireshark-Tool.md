---
title: Wireshark Tool
aliases:
  - Wireshark
tags:
  - digital-forensics
  - forensics-tools
  - network-forensics
  - packet-analysis
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Tools
difficulty: intermediate
---

# Wireshark Tool

> [!info]+ Key idea
>
> Wireshark is a current, open-source graphical protocol analyzer that reads packet captures and live traffic through libpcap or Npcap. It lets an examiner inspect packet headers, reassemble sessions, follow streams, and export objects from PCAP and PCAPNG files.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Capture integrity
>
> Preserve the original capture file and analyze a working copy. Record the capture method, interface, filter, clock source, and file hash. Live capture changes the analyst's system and should be used only under authorization.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Wireshark is a graphical network protocol analyzer. It captures traffic from a network interface or reads saved capture files and decodes hundreds of protocols. It is maintained by the Wireshark community and is current software.

Wireshark is the graphical counterpart of [[TShark-Tool]]. Both use the same dissection engine. Wireshark is best for exploration and visualization. TShark is best for scripting and bulk processing.

### Purpose and why it exists

Network evidence is stored as packets. A packet capture contains frames, headers, payloads, and timing information. Wireshark exists to translate those bytes into protocol fields that a human can read.

Typical uses include:

- Inspecting individual packets and protocol layers.
- Following a TCP or UDP conversation.
- Filtering traffic by address, protocol, or field.
- Reconstructing transferred files with Export Objects.
- Viewing conversation statistics and protocol hierarchies.
- Decrypting TLS traffic when keys are available.

### Importance in cybersecurity

Wireshark is the most widely used packet analyzer. It is a core tool in network troubleshooting, incident response, and network forensics. An examiner must understand both its power and its limits, especially around attribution and timestamps.

### Supported operating systems

Wireshark runs on Windows, Linux, macOS, and several Unix-like systems. On Windows it uses Npcap. On Linux and macOS it uses libpcap. The official site provides installers for major platforms.

### Supported evidence formats

| Format | Notes |
|---|---|
| PCAP | Classic capture format |
| PCAPNG | Newer format with multiple interfaces and metadata |
| Compressed capture | Supported in many builds |
| Live interface | Capture through Npcap or libpcap |
| Import from other tools | Formats produced by [[tcpdump-Tool]], [[Zeek-Tool]], and others |

### Current status and licensing

Wireshark is maintained and current. It is free software under an open-source license. The official site and documentation are authoritative.

### Key terminology

- Frame: the raw unit captured from the network interface.
- Packet: a network-layer unit inside a frame.
- Dissector: a module that decodes a protocol.
- Capture filter: a filter applied before capture, using Berkeley Packet Filter syntax.
- Display filter: a filter applied to an existing capture.
- Follow stream: reassembly of a conversation's payload.
- Conversation: traffic between two endpoints.

---

## 2. Technical internals: architecture and data structures

### Capture and dissection architecture

Wireshark reads frames through a capture engine built on libpcap or Npcap. Each frame is passed through a chain of dissectors. Each dissector decodes one protocol layer and hands off to the next.

```mermaid
flowchart TD
  A["Network interface or capture file"] --> B["Capture engine"]
  B --> C["Frame dissector"]
  C --> D["Ethernet and IP dissectors"]
  D --> E["TCP or UDP dissector"]
  E --> F["Application protocol dissector"]
  F --> G["Display filter engine"]
  G --> H["Packet list details and bytes"]
  H --> I["Follow stream and export objects"]
```

The diagram shows the path from a frame to human-readable views. Display filters operate after dissection. Follow stream and Export Objects operate on reassembled data.

### Capture filters and display filters

Capture filters use Berkeley Packet Filter syntax and decide what gets written to disk. Display filters use Wireshark's own syntax and decide what is shown. Confusing the two is a common beginner error.

### PCAP and PCAPNG

PCAP stores a global header and a sequence of packet records with timestamps. PCAPNG adds blocks that can describe multiple interfaces, comments, and metadata. PCAPNG is preferred for new captures when the tooling supports it.

### Reassembly and objects

Wireshark reassembles TCP segments into streams and can reconstruct transferred files. Export Objects supports protocols such as HTTP and SMB. Exported files are derived evidence and must be hashed separately.

### Timestamps

Capture timestamps come from the capturing host clock. Timezone settings and clock drift affect interpretation. Wireshark can display absolute or relative times. Relative time is useful for session sequencing but is not a wall-clock time.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Wireshark shows frames, protocol fields, payload bytes, conversations, and derived objects. A packet field is an observation. An attribution claim is an interpretation.

### Recovery mechanisms

Recovery of content happens through stream reassembly and object export. Reassembly depends on complete captures. Missing packets break reconstruction.

### Supported conclusions

Reasonable conclusions include:

- A frame with specific fields was captured at a recorded time.
- A conversation existed between two IP addresses and ports.
- An HTTP response carried a file with specific content.
- A DNS response mapped a name to an address at a point in time.

### Unsupported conclusions

Wireshark output alone does not prove:

- That a person sent a packet.
- That a source IP address identifies a specific device without context such as NAT or DHCP records.
- That an application action occurred at the exact timestamp shown.
- That a decrypted stream was not altered by a man-in-the-middle.

### Alternative explanations and reliability

NAT can hide original addresses. Packet loss can distort conversations. Encryption can hide content. Capture can miss traffic on a busy segment. State alternatives explicitly.

### Correlation

Correlate DNS responses with logs in `08-Log-Analysis/`. Correlate IPs with memory artifacts from [[Volatility-3-Tool]]. Correlate files exported from traffic with disk files in [[Autopsy]].

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Download Wireshark from the official site.
2. Install Npcap on Windows or ensure libpcap is present on Linux and macOS.
3. Install with appropriate privileges for live capture.
4. Confirm the version in the help menu.
5. Prepare a working copy of the capture file.

### Interface

The interface has these areas:

- Packet list pane: one row per frame with summary fields.
- Packet details pane: protocol layers and fields for the selected frame.
- Packet bytes pane: hexadecimal and ASCII view of the selected frame.
- Display filter bar: entry field for display filters.
- Menus and statistics tools: provide stream following, object export, and summaries.

### Command-line options and display filter examples

Wireshark itself is graphical. Its launcher has a small set of startup options, such as opening a capture file directly or selecting a configuration profile. Exact flags vary by release, so confirm them with the installed help command. There is no general-purpose analysis command line in Wireshark; use [[TShark-Tool]] for command-line analysis with the same dissectors.

| Filter | Meaning |
|---|---|
| `ip.addr == 10.0.0.1` | Traffic to or from an IP address |
| `tcp.port == 443` | Traffic with source or destination port 443 |
| `http.request` | HTTP request frames |
| `dns` | DNS protocol frames |
| `frame contains "example"` | Frames containing a byte string |

Wireshark has no single command-line option table for its graphical use. The equivalent command-line tool is [[TShark-Tool]].

### Practical example: examining an HTTP conversation

Objective: open a capture, filter HTTP requests, follow a TCP stream, and export a transferred object.

Prerequisites: Wireshark installed, a working copy of a PCAP file, and an output directory for exported objects.

Procedure:

1. Open the working-copy capture file.
2. Enter the display filter `http.request` and apply it.
3. Select a request and inspect the packet details pane.
4. Right-click and choose Follow, then TCP Stream.
5. Close the stream window and use File, Export Objects, HTTP.
6. Save exported files to the output directory.
7. Hash the original capture and each exported file.

The hash step can be scripted outside Wireshark.

```bash
# Purpose: hash the capture working copy before analysis.
sha256sum /evidence/capture_work.pcapng

# Purpose: hash exported objects after analysis.
find /cases/case001/wireshark_exports -type f -exec sha256sum {} \; > /cases/case001/export_hashes.txt
```

The first command records the capture hash. The second builds a manifest of exported objects. Both are derived evidence records.

#### Example input

A PCAPNG file containing a complete HTTP download of a small text file.

#### Expected output (illustrative, NOT_TESTED)

```text
No.  Time        Source        Destination   Protocol  Info
12   0.004512     10.0.0.5      203.0.113.10  HTTP      GET /file.txt
14   0.041233     203.0.113.10  10.0.0.5      HTTP      200 OK (text/plain)
```

The addresses and times are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: a GET request and a 200 response were shown. Interpretation: an HTTP transaction occurred in the capture. Unsupported conclusion: a specific person initiated the download.

#### Common errors

- No packets displayed: the display filter is too narrow.
- Capture file will not open: the format is unsupported or the file is corrupt.
- Follow stream is empty: the TCP conversation was incomplete.
- Export Objects shows nothing: the protocol is not supported or data was encrypted.

#### Troubleshooting

Clear the display filter to confirm packets are present. Check the capture file hash. Use [[TShark-Tool]] to count packets independently. Record all filter expressions used.

---

## 5. Advanced usage: decryption, statistics, and correlation

### TLS decryption

Wireshark can decrypt TLS traffic when session keys or a key log file are available. The key log typically records pre-master secrets for sessions. Decryption requires that keys correspond to the captured session. Decrypted content is derived evidence, and the presence of a man-in-the-middle must be considered.

### Statistics and conversations

Statistics tools show protocol hierarchies, conversations, endpoints, and I/O graphs. These help identify dominant talkers and unusual flows. Statistics are observations, not proof of intent.

### Large captures

Large captures consume memory. Use display filters carefully, capture with snap length limits where appropriate, and split analysis by time range. Preserve the original capture and work on copies.

### Anti-forensic indicators

Unexpected gaps, truncated sessions, or inconsistent timestamps can indicate packet loss or anti-forensic activity. Each has benign explanations too. State alternatives.

### Emerging techniques

Wireshark adds dissectors regularly. Validate new dissectors on synthetic traffic before relying on them. Cross-check important findings with [[TShark-Tool]] and [[Zeek-Tool]].

---

## Evidence-integrity considerations

- Preserve the original capture and analyze a working copy.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Record the capture interface, capture filter, snap length, and clock source.
- Keep the capture, working copy, exported objects, and reports separate.
- Hash exported objects and label them as derived evidence.
- A matching hash supports integrity. It does not establish authenticity.
- Do not claim that a source IP identifies a person without supporting context.

---

## Limitations

- Capture may miss traffic on busy or switched networks.
- Encryption hides content without keys.
- Timestamps depend on the capturing clock.
- Reassembly fails when packets are missing.
- Attribution is limited by NAT, DHCP, and spoofing.
- Graphical analysis is slower than scripted analysis for large data sets.

---

## Tool selection and comparative context

Wireshark is the most widely used graphical packet analyzer. It is not the right tool for every task. Selection depends on whether the examiner needs visual exploration, repeatable scripting, or high-level summaries.

| Need | Better fit | Reason |
|---|---|---|
| Interactive packet inspection | Wireshark | Rich graphical views and filters |
| Scripted field extraction | [[TShark-Tool]] | Same dissectors, command-line output |
| Lightweight capture | [[tcpdump-Tool]] | Minimal dependencies and filters |
| Structured connection logs | [[Zeek-Tool]] | High-level event records |
| Host-centric artifacts | [[NetworkMiner-Tool]] | Files, hosts, and credentials |

Wireshark is strongest during exploration. An examiner can follow a hunch, change a display filter, and inspect bytes immediately. It is less efficient for processing hundreds of captures identically, where TShark scripts are better.

Licensing is not a constraint. Wireshark is free software. The practical cost is that graphical work is harder to reproduce unless the examiner records every filter and setting.

A common mistake is confusing capture filters with display filters. A capture filter decides what is written to disk and cannot be undone. A display filter only changes what is shown. Record both separately.

Another mistake is assuming that a displayed hostname came from the packet. Name resolution can consult the analyst's own configuration. Use Wireshark with name resolution disabled when a finding depends on address values.

---

## Additional worked example: confirming a DNS finding

Objective: confirm a DNS response at packet level after seeing a lead in another tool.

Prerequisites: Wireshark installed, a working-copy capture, and a known domain name from a log or alert.

Procedure:

1. Hash the capture working copy.
2. Open the capture with name resolution disabled.
3. Apply the display filter `dns.qry.name contains "example"`.
4. Inspect the response's transaction identifier and answer address.
5. Follow any related TCP connection if present.
6. Record frame numbers and the exact filter expression.

```bash
# Purpose: hash the capture before analysis.
sha256sum /evidence/capture_work.pcapng

# Purpose: independently count DNS frames with TShark.
tshark -r /evidence/capture_work.pcapng -n -Y "dns" -q -z io,phs
```

The first command records integrity. The second provides an independent count using the same dissector library. Agreement is expected but confirms that the capture is readable.

#### Example input

A PCAPNG capture containing a DNS query and response for a domain seen in a log.

#### Expected output (illustrative, NOT_TESTED)

```text
12  0.004512  10.0.0.5  10.0.0.1  DNS  Standard query 0x4a2f A www.example.com
13  0.019842  10.0.0.1  10.0.0.5  DNS  Standard query response 0x4a2f A 203.0.113.10
```

The addresses and identifiers are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: a query and response share a transaction identifier. Interpretation: a DNS resolution was observed in the capture. Unsupported conclusion: a person visited the site or the address belonged to a named organization at that time.

#### Error handling

If no response appears, the resolver may have failed or the capture may be incomplete. If the address differs from a log entry, consider caching, multiple resolvers, or clock differences. State alternatives.

---

## Reporting and documentation checklist

Record the following for each Wireshark examination.

- The capture path, size, and hash algorithm and value.
- The Wireshark version and platform.
- The exact display filters used.
- Whether name resolution was enabled.
- Frame numbers for every cited packet.
- The disabling or enabling of protocol preferences that changed decoding.
- Any TLS key material used and its source, without exposing secrets.
- Exported objects and their hashes.
- Cross-checks with [[TShark-Tool]] or [[Zeek-Tool]].
- Separation of observation, interpretation, and assumption.

This checklist makes packet-level findings reviewable by another examiner.

---

## Common workflow sequence

A Wireshark examination follows a stable order. Verify the capture hash. Open a working copy. Inspect protocol hierarchy for an overview. Apply targeted display filters. Inspect packet details and bytes. Follow streams where reassembly helps. Export objects. Record frame numbers and filters. Cross-check with TShark. Report with limitations.

Starting with protocol hierarchy prevents tunnel vision. A dominant protocol or unexpected endpoint can redirect the question before deep inspection begins.

Capture completeness limits every conclusion. A capture taken at one point sees only traffic that crossed that point. Switched networks, filtering, and encryption all restrict visibility. Write "observed in the capture" rather than "occurred on the network."

---

## Extended discussion: what Wireshark can and cannot establish

Wireshark is an excellent instrument for observing traffic. It is not an attribution engine. Understanding that boundary prevents some of the most common reporting errors in network forensics.

A frame observed on an interface proves that the capturing system saw that frame. It does not prove that the frame originated at the displayed source address in the way a person might assume. Source addresses can be spoofed. Private addresses can be translated by NAT. A host can use multiple addresses. DHCP records, authentication logs, and asset inventories are needed to connect an address to a device, and device identity is still not person identity.

Timestamps are another boundary. Wireshark shows when the capturing host recorded a frame. That time depends on the host clock. Clock drift, timezone configuration, and capture buffering all affect the value. A packet timestamp is not the time a person clicked a link. Use relative times for sequencing and state the clock source when writing absolute times.

Decryption introduces another limit. When Wireshark decrypts TLS with key material, the resulting bytes reflect the session as observed at the capture point. An interception proxy could have altered those bytes. Report decrypted content as observed in the capture, and consider whether a trusted endpoint or a middlebox could have changed it.

Capture completeness is the final boundary. A capture point sees only traffic that crosses it. A switch limits visibility to broadcast and directed traffic unless spanning or tapping is configured. Wireless captures can miss frames from distant clients. Encryption can hide payloads. An examiner should write "not observed in this capture" rather than "did not happen."

These limits do not reduce Wireshark's value. They define the correct language for its findings. A strong report cites frame numbers, filter expressions, capture settings, and corroborating sources. It separates the packet fact from the inference drawn from it.

For large investigations, Wireshark works best in combination with other tools. [[Zeek-Tool]] provides compact connection records, [[Suricata-Tool]] provides rule-based leads, and [[TShark-Tool]] reproduces filter results in scripts. Agreement across tools increases confidence because each tool derives evidence through a different path.

---

## Related notes

- [[TShark-Tool]] — command-line counterpart using the same dissectors.
- [[tcpdump-Tool]] — lightweight capture tool.
- [[Zeek-Tool]] — produces structured logs from traffic.
- [[NetworkMiner-Tool]] — host-centric traffic analysis.
- [[Scapy-Tool]] — packet crafting and parsing.
- [[Suricata-Tool]] — signature-based detection on traffic.
- [[PCAP-and-PCAPNG]] — capture file formats.
- [[Evidence-Integrity]] — governing rules for derived evidence.

For topics outside this domain, use path text: `01-Networking-Fundamentals/`, `03-Network-Security/`, `08-Log-Analysis/`.

---

## References

- [Wireshark](https://www.wireshark.org/) — Wireshark Foundation and community. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark contributors. Accessed 2026-11-27.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
