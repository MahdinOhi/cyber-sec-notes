---
title: Packet Capture
aliases:
  - Network Packet Capture
  - Traffic Capture
tags:
  - digital-forensics
  - network-forensics
  - capture
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: intermediate
---

# Packet Capture

> [!info]+ Key idea
>
> Packet capture records network frames at a chosen point and stores them for later examination. The capture point, filter, snapshot length, and clock determine what the evidence contains. Capture must be authorized, documented, and verified before analysis begins.

## Introduction

Packet capture is the process of copying network frames and writing them to storage. It is the main source of full-content network evidence. A capture can show protocol headers, payloads, and timing. It can also miss traffic, truncate packets, or record wrong times. The value of a capture depends on how well those limits are understood.

This note explains how captures are generated. It covers sensors, access methods, filters, snapshot length, buffers, and timestamps. It also covers the integrity work that turns a file into evidence. See [[Full-Packet-Capture]] for capture strategy, [[PCAP-and-PCAPNG]] for file formats, and [[Packet-Analysis]] for examination methods.

> [!warning]+ Authorization rule
>
> Capture only on networks you own or have written permission to monitor. For learning, use prepared PCAP files or an isolated lab network. Never capture traffic from systems you do not control.

## Fundamentals

### Definition and purpose

A packet capture is a record of frames observed at a network interface over a period. A frame (a link-layer unit such as an Ethernet frame) carries a packet plus a local header. The capture tool writes each frame with a timestamp and length into a file.

The purpose is preservation. A capture lets an investigator examine traffic after the event. It also lets another examiner repeat the examination. This is different from watching traffic live. Live viewing is transient. A capture is durable.

### When capture is useful

Capture is useful when content matters. Examples include:

- Recovering a file transferred over a network.
- Reading DNS query names and HTTP request lines.
- Reconstructing a TCP conversation.
- Inspecting TLS handshake metadata.
- Measuring exact timing between events.

Capture is less useful when only scope matters. Flow records are cheaper for long-term volume analysis. See [[Flow-Records]].

### Core terms

| Term | Meaning |
|---|---|
| Sensor | A host or device that records frames. |
| Interface | The network connection where frames are observed. |
| Monitor mode | A wireless interface mode that captures all frames on a channel. |
| Promiscuous mode | A mode that accepts frames not addressed to the local interface. |
| Tap | A hardware device that copies traffic without changing it. |
| Span port | A switch feature that mirrors selected traffic to another port. |
| Snaplen | The maximum number of bytes saved from each frame. |
| Ring buffer | A fixed-size buffer that overwrites old packets when full. |

Promiscuous mode does not capture all traffic on a switched network. It only accepts frames that reach the interface. A switch still limits delivery. This is a common misconception for students.

### A simple example

An investigator has a prepared PCAP file from a lab. They open it with a protocol analyzer and see 200 frames. The first three frames are a TCP handshake. The next frames carry an HTTP request and response. The investigator records the file hash before opening it and uses a working copy for analysis. The original stays untouched.

## Technical Internals

### Capture workflow

The diagram below shows how a capture is created. Each stage can change what the evidence contains. The investigator documents every stage.

```mermaid
flowchart TD
  A["Authorize scope"] --> B["Choose capture point"]
  B --> C["Select access method"]
  C --> D["Set filter and snaplen"]
  D --> E["Configure clock and storage"]
  E --> F["Capture frames to file"]
  F --> G["Stop and seal file"]
  G --> H["Hash and verify capture"]
  H --> I["Create working copy"]
```

The access method at stage C may be a tap, a span port, or a host sensor. The filter at stage D decides which frames are recorded. The clock at stage E decides timestamps. The hash at stage H links the sealed file to the evidence record. Skipping a stage does not remove the need to explain it. An undocumented stage becomes an unknown in the report.

### Access methods

A tap copies traffic without changing it. It sits inline on a cable and sends a copy to the sensor. It needs physical access and a correct port speed. A tap is reliable for the segment it covers.

A span port mirrors traffic from one or more switch ports to another port. It is easy to deploy. It can drop frames when the mirrored volume exceeds the port capacity. The sensor should check for drops before trusting the capture.

A host sensor runs on the endpoint. It sees traffic sent and received by that host. It may capture before encryption or after decryption. This gives content that a network tap cannot see. It does not see traffic between other hosts.

Wireless capture uses monitor mode. The interface records frames on a chosen channel. It cannot see all channels at once. Wireless frames may also include management traffic that wired captures never see.

### Capture libraries and drivers

Most tools use libpcap (a portable packet capture library) on Linux and macOS, or Npcap (a Windows packet capture driver) on Windows. The library opens the interface, applies a filter, and delivers frames to the application. It also writes capture files in PCAP or PCAPNG format.

On Linux, the kernel provides packet sockets. The library asks the kernel for copies of frames. The kernel can filter in kernel space using a compiled BPF program. This reduces the number of frames copied to user space. See [[tcpdump]] and [[TShark]] for tool-level detail.

### Capture filters

A capture filter uses Berkeley Packet Filter syntax, often called BPF (a language for selecting packets). It runs before storage. Frames that do not match are never written. This saves space but destroys evidence of excluded traffic.

Common BPF primitives include:

- `host 192.0.2.10` selects traffic to or from that address.
- `src host 192.0.2.10` selects traffic from that address.
- `dst port 53` selects traffic to that port.
- `tcp` and `udp` select by transport protocol.
- `ether host 00:11:22:33:44:55` selects by MAC address.
- `vlan 10` selects a virtual local area network identifier.

Primitives combine with `and`, `or`, and `not`. Parentheses group expressions. A capture filter cannot read application fields such as a DNS name. For that, use a display filter after capture. See [[Wireshark]] and the distinction in [[Packet-Analysis]].

### Snapshot length and truncation

Snapshot length limits the bytes stored from each frame. A small value keeps captures small. A value of 96 bytes usually retains link, IP, and transport headers. It cuts most payload. A value of 65535 bytes stores the full frame on most links.

The capture record stores both captured length and original length. When captured length is smaller, the frame was truncated. An investigator checks these values before claiming that payload exists. A capture taken with a small snaplen cannot support file recovery.

### Buffers and packet loss

A sensor copies frames into a buffer before writing them to disk. If frames arrive faster than they are written, the buffer fills. The sensor then drops frames. This is capture loss (missing packets caused by the sensor, not the network).

Loss can also occur at a span port or a congested link. The investigator must distinguish these causes. Capture tools report dropped packet counts. The count belongs in the evidence record. A capture with drops still has value, but it cannot prove that an event did not occur.

Ring buffers overwrite old data when full. They are useful for continuous capture with limited storage. They are risky for evidence because the oldest frames disappear. A forensic capture should use enough storage to avoid overwrite during the target window.

### Timestamps

A capture records the time the sensor observed each frame. Most formats use seconds since the Unix epoch plus microseconds or nanoseconds. The sensor clock may be synchronized with Network Time Protocol. Even synchronized clocks drift.

The investigator records the timezone of the sensor and the synchronization method. All times are converted to Coordinated Universal Time for analysis. Clock drift between sensors is estimated and recorded. A packet timestamp is an observation of the sensor clock, not proof of when a person acted.

### Evidence metadata

A capture file should be recorded with an identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, and transfer history. The hash is computed on the sealed original. The working copy is verified against it. A matching hash supports integrity, not authenticity.

## Forensic Analysis

### Observing capture quality

Before analysis, the investigator checks capture quality.

- Open the capture statistics and read packet counts.
- Check the time range against the expected window.
- Read the dropped packet count if available.
- Check captured length versus original length for truncation.
- Confirm the link type and any VLAN tags.
- Verify the file hash against the record.

Each check produces a fact. A short time range may mean the sensor stopped early. Drops may mean the span port was overloaded. Truncation may mean the snaplen was too small. These facts shape what conclusions are possible.

### Artifacts created by capture

Capture creates packet records with timestamps and lengths. It also creates tool logs, such as the command line used and the interface settings. Some tools write a separate statistics file. These are all part of the evidence set.

Derived artifacts include protocol lists, conversation lists, and extracted objects. Each derived artifact is new evidence. It needs a name and a hash. It must not be confused with the original capture.

### Supported and unsupported conclusions

A capture can support statements about frames it actually contains. It cannot support statements about frames it never recorded.

Supported: the capture contains a TCP SYN at a recorded time from one address to another. Unsupported: no other connections occurred during the window. The second statement is unsupported because the capture may have gaps.

Another example: a capture taken at a perimeter sees traffic crossing that perimeter. It cannot show traffic that stayed inside. The report states the capture point. That statement limits the conclusion.

### Alternative explanations

Missing frames have several causes. The filter may have excluded them. The sensor may have dropped them. The span port may have missed them. The traffic may not have crossed the capture point. The investigator lists these alternatives rather than assuming one.

Wrong timestamps have several causes. The sensor clock may drift. The timezone may be misconfigured. The file may have been converted by a tool that changed time fields. Each cause needs a different check.

### Reliability and limitations

Capture is reliable for what it recorded. It is silent about what it missed. It may show encrypted payloads as unreadable bytes. It may show network address translation addresses rather than original ones. It may include traffic from many users on a shared segment, which raises privacy concerns.

The investigator states these limits in the report. A clear limit is better than an implied certainty. See [[Network-Forensic-Limitations]].

### Correlation

Capture evidence is strongest with other sources. Compare capture times with firewall logs. Compare addresses with DHCP logs to map a MAC address to a host. Compare domain names with DNS server logs. Compare suspicious connections with endpoint process lists. See [[DHCP-Analysis]], [[DNS-Analysis]], and [[Network-Timeline-Analysis]].

## Practical Implementation

This section shows capture and inspection commands on a prepared lab capture. All examples read files. None capture live traffic. The commands are labeled NOT_TESTED.

### Objective and dependencies

The objective is to read a prepared capture, list conversations, and apply a display filter. Dependencies are TShark (the command-line form of Wireshark) and Python 3 with Scapy. Install TShark with the system package manager. Install Scapy with pip.

```bash
sudo apt-get install tshark
python3 -m pip install scapy
```

The first command installs TShark on Debian-based systems. It needs administrator rights. The second installs Scapy into the Python environment. Use a virtual environment where possible.

### Reading a capture with TShark

```bash
tshark -r prepared_lab_capture.pcap -q -z conv,tcp
```

The `-r` flag reads a file. The `-q` flag quiet mode suppresses per-packet output. The `-z conv,tcp` option prints a TCP conversation list. Expected output is a table of address and port pairs with byte and packet counts. Exact values depend on the lab capture.

The command reads only. It writes no file. It applies no capture filter because the file already exists. The output is analytical output and should be stored with a new name and hash if kept.

### Applying a display filter

```bash
tshark -r prepared_lab_capture.pcap -Y "dns.qry.name contains \"lab\"" -T fields -e frame.time_epoch -e dns.qry.name
```

The `-Y` flag applies a display filter after reading. The filter selects DNS queries whose name contains the text. The `-T fields` option prints selected fields. The `-e` flags choose the timestamp and query name.

A display filter does not change the file. It only selects which packets are shown. A capture filter would have changed which packets were stored. Confusing the two is a common error. See [[Packet-Analysis]].

### Python inspection with Scapy

```python
from scapy.all import IP, TCP, UDP, PcapReader

def conversations(path):
    pairs = set()
    with PcapReader(path) as reader:
        for pkt in reader:
            if IP in pkt and TCP in pkt:
                pairs.add((pkt[IP].src, pkt[IP].dst, int(pkt[TCP].dport)))
            elif IP in pkt and UDP in pkt:
                pairs.add((pkt[IP].src, pkt[IP].dst, int(pkt[UDP].dport)))
    return sorted(pairs)

for row in conversations("prepared_lab_capture.pcap"):
    print(row)
```

`PcapReader` streams the file. A set removes duplicate conversations. The tuple contains source address, destination address, and destination port. The code reads only and prints to standard output.

### Error handling and integrity

Missing files, wrong formats, and permission errors are common. Catch them and record the message. Never write output into the directory that holds the original evidence. Use a separate working directory and label derived files.

### Limitations

TShark display filters depend on dissectors. An unknown protocol may show as raw data. Scapy may not parse every protocol. Both tools read the file as given. Neither can restore packets that were dropped or truncated during capture.

> [!note]+ Validation status
>
> Commands and Python example: NOT_TESTED. Illustrative output only. No live capture was performed.

## Advanced Analysis

### Automation

Automated capture systems use a scheduler and a retention policy. They start capture at a defined time and stop at another. They write to a dedicated store and compute hashes automatically. Alerts can trigger a longer retention window. Every automated action is logged.

Automation must handle failure. A full disk stops capture. A wrong filter records nothing. Monitoring checks disk space, drop counts, and file integrity. These checks turn a capture system into a reliable evidence source.

### Capture strategy

A forensic team decides where to place sensors before an incident. Key points include network boundaries, server VLANs, and remote access gateways. Coverage is documented with diagrams. The team accepts that some segments will not be covered.

Strategy also covers retention. Full capture may be kept for days. Flows may be kept for months. The team chooses values based on risk and budget. Investigators must know the values so they can state what evidence may be gone.

### Encrypted traffic and capture

Encryption does not prevent capture. It prevents reading payload. A capture still shows addresses, ports, timing, and handshake metadata. Server name indication and certificates may be visible in some TLS handshakes. Newer protocols hide more. See [[HTTPS-and-TLS-Analysis]] and [[Encrypted-Traffic-Analysis]].

### Cloud and virtual networks

Cloud capture uses virtual taps or agent-based collection. The provider may limit capture duration and scope. Virtual networks change endpoints quickly, so address-based filters may miss traffic. Investigators rely on provider logs and flow-like records. They document the provider's retention policy.

### Anti-forensic indicators

An adversary may create high-volume traffic to fill capture storage. They may use encryption to reduce the value of captured payload. They may shift to protocols that the sensor does not decode. These behaviors are indicators. They also create operational risk for the capture system.

### Large-scale processing

Large organizations capture many terabytes per day. They use distributed sensors and central indexes. Analysts query indexes first, then retrieve relevant capture windows. Retrieval must preserve the original file and hash. Sampling reduces storage but limits conclusions.

### Research and emerging techniques

Capture methods evolve with link speeds and protocols. Higher speeds require faster storage and better buffers. New encapsulation formats, such as virtual extensible local area network, change how frames appear. Investigators test tools against synthetic captures before using them on case evidence.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For Packet Capture, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For packet capture, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on packet capture must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For Packet Capture, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For packet capture, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

### Peer review

Peer review checks the work of the examiner. A reviewer verifies the hash, repeats a key filter, and compares findings with observations. The reviewer asks whether any conclusion outruns the evidence. They also ask whether alternative explanations were considered. Review findings and their resolution are recorded.

### Documentation standards

Documentation should be complete enough for a stranger to follow. It includes the evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash, verification status, storage location, and transfer history. It also includes every examination step.

Short notes taken during analysis are useful but must be kept with the case record. Loose notes that are lost break the chain of explanation. A disciplined investigator writes observations as they happen and later organizes them into the report.

### Testimony readiness

A finding may be explained in a formal setting. The examiner should be able to state what they did, why they did it, and what the result was. Clear notes make this possible. The examiner distinguishes what they saw from what they concluded. They avoid claims beyond the evidence.

Preparation includes reviewing the report, the hashes, and the tool versions. It also includes revisiting alternative explanations. A reviewer may ask why another explanation was rejected. The answer should refer to evidence, not preference.

### Revision and correction

Mistakes happen. A wrong filter, a bad timezone, or a miscopied value can enter a report. The correction is documented, not hidden. The report records what changed and why. The original record stays intact so the change can be reviewed.

For Packet Capture, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

## Summary

Packet capture records frames at a chosen point. The access method, filter, snaplen, and clock determine what is recorded. Capture loss and truncation are common and must be documented. Preserve the original, hash it, and analyze a working copy. Use prepared captures or authorized lab networks for all learning.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — The Tcpdump Group. Accessed 2026-11-27.
- [pcap-filter man page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — The Tcpdump Group. Accessed 2026-11-27.
- [libpcap](https://www.tcpdump.org/) — The Tcpdump Group. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [SWGDE Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
