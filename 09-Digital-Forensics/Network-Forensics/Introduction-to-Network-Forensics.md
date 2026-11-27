---
title: Introduction to Network Forensics
aliases:
  - Network Forensics Fundamentals
  - Network Forensics Overview
tags:
  - digital-forensics
  - network-forensics
  - introduction
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: beginner
---

# Introduction to Network Forensics

> [!info]+ Key idea
>
> Network forensics examines digital evidence that travels across communication networks. It preserves packet captures and flow records, analyzes them on verified working copies, and reports what the evidence supports while stating clearly what it cannot prove.

## Introduction

Network forensics is the branch of digital forensics that studies network traffic and network activity. It answers questions such as: which systems communicated, when they communicated, what protocols they used, and what data crossed the wire. The answers come from recorded network evidence, not from guesswork.

This note introduces the field. It defines the core terms, explains why network evidence matters, and shows how a network investigation fits inside the wider forensic lifecycle. Later notes in this module deepen each area. See [[Network-Evidence]] for the types of evidence, [[Packet-Capture]] for how captures are created, [[PCAP-and-PCAPNG]] for file formats, and [[Network-Intrusion-Investigation]] for a full investigation workflow.

> [!warning]+ Authorization rule
>
> Capture traffic only on networks you own or have written permission to monitor. Use prepared captures or isolated lab networks for all learning. Never capture or analyze traffic from systems you do not control.

Network forensics differs from live network monitoring. Monitoring looks for problems in real time. Forensics preserves a record, then examines that record later under controlled conditions. The record must survive challenge. That means the investigator must protect integrity, document every step, and separate facts from interpretations.

The discipline also differs from general network engineering. An engineer configures devices to make traffic flow well. A forensic examiner studies what already happened. The examiner does not change the network under investigation unless the scope allows it. Even then, every change is recorded because it can affect the evidence.

## Fundamentals

### Definition and purpose

Network forensics applies the scientific method to network evidence. An investigator identifies sources of network data, preserves them, verifies their integrity, examines working copies, tests hypotheses, and reports findings. The purpose is to reconstruct events with supporting evidence and to state the limits of that reconstruction.

The main goals are:

- Reconstruct communication between hosts.
- Identify the protocols and applications in use.
- Recover transferred files or messages where possible.
- Detect malicious activity such as scanning, command and control, or data theft.
- Correlate network events with host, log, and memory evidence.
- Produce a report that another examiner can repeat.

A repeatable report matters. In a professional case, another examiner should be able to take the same evidence, follow the documented steps, and reach the same observations. If the steps are vague, the findings are weak. This is why tool names, versions, and exact filters are recorded.

### Why network evidence matters

Networks connect almost every modern system. When a person or process acts over a network, the network often records a trace. A web request, a file download, a login, or a beacon to a remote server all leave evidence. This evidence can exist even when the endpoint is unavailable, wiped, or encrypted.

Network evidence also has a time dimension. Packets carry timestamps. Flow records carry start and end times. These timestamps help build timelines. Timelines help investigators order events and test explanations.

Three practical reasons make network evidence valuable. First, it can outlive the endpoint. A laptop may be lost, but a sensor may still hold the traffic it sent. Second, it can show remote activity. An attacker may never touch the local disk in a way that leaves a file, yet the network still records the connection. Third, it can reveal scope. Counts and destinations show how widely an incident spread.

### Core terminology

A student should learn a small set of terms first.

| Term | Meaning |
|---|---|
| Packet | A formatted unit of data sent over a network. It contains headers and payload. |
| Frame | A packet wrapped in a link-layer header, such as Ethernet. |
| Flow | A set of packets that share key attributes, such as the same addresses and ports. |
| Capture | A recorded collection of packets, usually stored as a PCAP or PCAPNG file. |
| Sensor | A device or host that records traffic at a specific point. |
| Working copy | A verified duplicate of evidence used for analysis. |
| Artifact | An observable item of evidence, such as a DNS query or a TLS certificate. |
| Key idea | The central message of an analysis, stated in one or two sentences. |
| Baseline | A measured description of normal traffic used for comparison. |

Other terms appear throughout this module. A protocol (a set of rules for communication) defines how systems exchange data. A handshake (an initial exchange that sets up communication) establishes parameters before data flows. Metadata (data about data) describes a communication without revealing its content. A five-tuple (source address, source port, destination address, destination port, and protocol) identifies a flow.

### Historical background

Early network forensics grew from packet sniffers used for troubleshooting. Tools such as tcpdump (a command-line packet analyzer) let engineers read packets directly. Wireshark (a graphical protocol analyzer) made deep inspection practical. Over time, investigators adopted these tools for evidence work. They added procedures for integrity, documentation, and reporting.

As networks grew, full capture became expensive. Flow export emerged to record summaries at scale. Cisco NetFlow and later the IETF IPFIX standard made flow records common. Today an investigator often combines both: flows to find interesting traffic, and full captures to inspect it. See [[NetFlow]], [[IPFIX]], and [[Full-Packet-Capture]].

### How the field fits the forensic lifecycle

The forensic lifecycle has phases: preparation, identification, preservation, acquisition, examination, analysis, documentation, and presentation. Network forensics touches each phase.

- Preparation. The organization places sensors and sets retention policies before an incident.
- Identification. The investigator decides which captures and logs are relevant.
- Preservation. The original capture is locked and hashed.
- Acquisition. A working copy is made for analysis.
- Examination. Protocols are decoded and artifacts listed.
- Analysis. Hypotheses are tested against the evidence.
- Documentation. Every step and result is recorded.
- Presentation. Findings and limits are reported.

Skipping a phase weakens the case. Analysts often want to jump to examination. The integrity work must come first.

### A simple example

Imagine a lab network with one client and one server. The client requests a web page. A sensor records the exchange. The investigator opens the capture and sees a TCP handshake, a DNS lookup, an HTTP GET request, and a response. Each observation is separate. The investigator then forms an interpretation: the client visited that page at that time. The assumption is that the capture clock matched real time. The report must state that assumption.

This example shows the basic chain. Observation leads to interpretation. Interpretation depends on assumptions. The investigator writes all three down. A different assumption, such as a clock that was five minutes fast, changes the reported time but not the observed sequence.

## Technical Internals

### Where network evidence comes from

Network evidence is created at several points.

- Endpoints create packets when applications communicate.
- Network devices such as switches and routers forward packets.
- Sensors copy packets to a storage device for later analysis.
- Flow exporters summarize traffic and send records to a collector.
- Firewalls, proxies, and intrusion detection systems create logs about traffic.

Each point sees a different view. An endpoint sees traffic addressed to it. A sensor on a span port sees traffic passing a switch. A flow collector sees summaries, not payloads. A proxy sees application-level detail for traffic that passes through it. An investigator must know the capture point before interpreting the evidence.

### Capture points compared

| Capture point | What it sees | Strength | Main limit |
|---|---|---|---|
| Endpoint host | Traffic sent or received by that host | Includes decrypted data before encryption | Only one host |
| Tap | All traffic on a cable segment | Complete copy without address changes | Needs physical access |
| Span port | Mirrored traffic from a switch | Easy to deploy | May drop packets under load |
| Router or firewall | Traffic crossing a boundary | Good for perimeter view | May miss internal traffic |
| Flow collector | Summaries from exporters | Scales to large networks | No payload |
| Proxy | Application traffic through the proxy | Rich application metadata | Misses traffic that bypasses it |

The table shows why one source rarely answers every question. Investigators combine sources and compare them. A disagreement between sources is not an error. It is a clue about where traffic was missed or transformed.

### The network evidence stack

Network data has layers. This mirrors the Open Systems Interconnection model (a reference model with seven layers) and the TCP/IP model.

1. Link layer. Ethernet frames, MAC addresses, VLAN tags.
2. Network layer. IP addresses, TTL, fragmentation.
3. Transport layer. TCP or UDP ports, sequence numbers, flags.
4. Application layer. DNS, HTTP, TLS, DHCP, SMTP, and other protocols.

A capture often contains all four layers. A flow record usually contains only layers three and four. This difference explains why captures answer content questions and flows answer volume questions. See [[Flow-Records]] and [[Packet-Analysis]].

Each layer adds a header. A header (control data placed before the payload) tells the receiving system how to handle the data. An Ethernet header carries MAC addresses. An IP header carries addresses and a time-to-live value. A TCP header carries ports and sequence numbers. An application header carries items such as an HTTP method or a DNS query name. The investigator reads these headers in order.

### Capture workflow

The diagram below shows a typical network forensic workflow. The investigator plans first, then acquires, verifies, analyzes, and reports. Each step produces a record.

```mermaid
flowchart TD
  A["Define scope and authorization"] --> B["Identify evidence sources"]
  B --> C["Configure sensor and capture"]
  C --> D["Preserve original capture"]
  D --> E["Hash and verify integrity"]
  E --> F["Create verified working copy"]
  F --> G["Analyze working copy"]
  G --> H["Correlate with other evidence"]
  H --> I["Report findings and limits"]
```

The workflow is linear in the diagram, but real investigations repeat steps. An analyst may return to the original capture after a new question appears. The original stays untouched. The working copy absorbs all analysis. The hash at step E links the original to every copy made from it.

The scope at step A is a control, not a formality. It states which networks, time ranges, and protocols may be examined. Evidence collected outside the scope may be unusable. Scope also protects privacy by limiting what the investigator reads.

### Acquisition mechanisms

A sensor captures traffic using a library such as libpcap (a portable packet capture library) or a native operating system interface. On Linux, the AF_PACKET socket receives copies of frames. On Windows, the Npcap driver provides similar access. The sensor writes packets to disk in a standard format.

Capture methods include:

- A tap (a hardware device that copies traffic without changing it).
- A span port (a switch feature that mirrors traffic to another port).
- A host sensor installed on an endpoint.
- A network security sensor that also generates alerts.

Each method has limits. A span port can drop packets under load. A tap needs physical access. A host sensor sees only that host's traffic. The investigator records the method because it shapes what the evidence contains.

### Timestamp mechanics

Most capture formats store time as seconds since the Unix epoch (1970-01-01 00:00:00 Coordinated Universal Time) plus a fractional part. The fractional part may be microseconds or nanoseconds. The capture usually records time in Coordinated Universal Time, but the analyst must verify this. A device with a wrong timezone can write local time into a field that others read as Coordinated Universal Time.

Clock drift (a gradual difference between a clock and true time) is another concern. Two sensors may disagree by seconds or minutes. An investigator estimates drift by comparing known events, such as a heartbeat seen by both sensors. The estimate and its uncertainty are recorded. No timestamp should be reported as exact without this check. See [[Network-Timeline-Analysis]].

### Integrity and metadata

A capture file is evidence. The investigator records its identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and hash value, verification status, storage location, and transfer history. A matching hash supports integrity. It does not prove authenticity or correct collection. This distinction appears again in [[PCAP-and-PCAPNG]].

> [!important]+ Working-copy rule
>
> Preserve the original capture. Analyze a verified working copy. Derived files, extracted objects, and exported text are new evidence with their own names and hashes. Never treat them as interchangeable with the original.

## Forensic Analysis

### Observable evidence

Network analysis begins with observations that a tool can reproduce. Common observations include:

- A packet with a timestamp, source address, destination address, and protocol.
- A TCP handshake between two endpoints.
- A DNS query for a domain name and the returned address.
- An HTTP request line, a host header, and a status code.
- A TLS ClientHello with a server name and a certificate from the server.
- A DHCP exchange that assigned an address to a MAC address.

Each observation is a fact about the capture. The capture may be incomplete or altered. The investigator states which tools produced each observation.

### Artifact creation and storage

Artifacts are created when protocols run. A DNS query creates a request packet and usually a response. A TCP connection creates handshake, data, and teardown packets. A flow exporter creates records at intervals. These artifacts live in capture files, flow collectors, device logs, and application logs.

Recovery depends on where the artifact was stored. Payload data exists only if the capture recorded it. Flow records keep counts, not content. Logs keep what the device chose to record. An investigator cannot recover a file from a flow record. They may recover it from a full capture. See [[Full-Packet-Capture]] and [[File-Extraction-from-Captures]].

| Source | Typical artifacts | Can it show payload? |
|---|---|---|
| Full packet capture | Headers and payload for recorded packets | Yes, if snaplen allowed it |
| Flow records | Addresses, ports, bytes, packets, times | No |
| Firewall log | Allowed or denied connections, policy names | No |
| Proxy log | URLs, methods, user names, status codes | Partial |
| DNS server log | Query names, response codes, clients | No |

### Supported and unsupported conclusions

Good forensic writing separates three levels.

- Observation. The capture contains a TCP SYN from 192.0.2.10 to 192.0.2.20 on port 443.
- Interpretation. The client attempted to open a TLS connection to the server.
- Assumption. The capture clock matched the server clock within one second.

Supported conclusions follow directly from observations. Unsupported conclusions go beyond them. A single SYN does not prove a successful connection. A DNS query does not prove a user visited the site. An IP address does not identify a person. The investigator must say so.

Consider a worked example. A capture shows 500 DNS queries for a single long domain from one client over ten minutes. Observation: the queries exist with those timestamps. Interpretation: the client resolved that domain repeatedly. Assumption: the client's clock matched the sensor. Possible explanations include a misconfigured application, a software update check, or tunneling. The report lists all three and states which evidence would separate them.

### Alternative explanations

Most artifacts have more than one explanation. A long outbound transfer may be a backup or data theft. A periodic beacon may be a health check or command and control. A malformed packet may be an attack or a buggy application. The investigator lists plausible alternatives and states what evidence would distinguish them.

A useful habit is to write the alternative before the conclusion. This reduces confirmation bias (the tendency to favor the first explanation). The investigator asks what else could produce the same observation. If nothing else fits, the conclusion is stronger. If several fit, the finding stays narrow.

### Reliability and limitations

Network evidence has known limits.

- Capture may miss packets. Dropped packets break reconstruction.
- Encryption hides application payloads. Metadata may remain visible.
- Timestamps may drift or use a different timezone.
- Network address translation may hide the original source address.
- The capture point may not see all traffic.

These limits do not make network evidence useless. They define what it can prove. See [[Network-Forensic-Limitations]] and [[Encrypted-Traffic-Analysis]].

### Correlation

Network evidence becomes stronger when it agrees with other sources. A DNS query in a capture can be compared with a DNS server log. A web request can be compared with a web server log. A suspicious connection can be compared with a process list from memory forensics. Correlation turns isolated artifacts into a coherent timeline. See [[Network-Timeline-Analysis]].

Correlation has rules. Compare times only after timezone and drift correction. Compare identifiers carefully; an IP address may be shared through network address translation. Compare directions; a server may show the same conversation from the opposite side. Record each match and each mismatch. A mismatch is as informative as a match.

## Practical Implementation

This section shows a minimal Python example that opens a prepared capture and reports basic counts. The goal is to demonstrate structure, not to present captured output as fact. The code is labeled NOT_TESTED because it was written for teaching and not executed here.

### Objective and dependencies

The objective is to count packets and protocols in a read-only capture. Dependencies are Python 3 and the Scapy library (a Python library for packet crafting and analysis). Install Scapy with the command below.

```bash
python3 -m pip install scapy
```

The command installs the library into the Python environment. It needs no administrator rights in a virtual environment. Use a virtual environment to avoid changing system packages. A virtual environment (an isolated Python installation) keeps project libraries separate from system libraries.

### Complete code

```python
from collections import Counter
from scapy.all import IP, TCP, UDP, PcapReader

CAPTURE = "prepared_lab_capture.pcap"

def summarize(path):
    totals = Counter()
    with PcapReader(path) as reader:
        for pkt in reader:
            if IP in pkt:
                if TCP in pkt:
                    totals["tcp"] += 1
                elif UDP in pkt:
                    totals["udp"] += 1
                else:
                    totals["ip_other"] += 1
            else:
                totals["non_ip"] += 1
    return totals

if __name__ == "__main__":
    result = summarize(CAPTURE)
    for name in sorted(result):
        print(name, result[name])
```

### Structure and key functions

`PcapReader` opens the file in a streaming fashion. It does not load every packet into memory. The loop reads each packet once. `Counter` accumulates counts by protocol. The `if IP in pkt` test checks whether the packet contains an IP layer. The `if __name__` guard runs the code only when the file is executed directly.

Streaming matters for large captures. A capture of several gigabytes may not fit in memory. `PcapReader` reads one packet at a time, so memory use stays low. The tradeoff is that the file is read once. Any second pass requires reopening it.

### Execution and expected output

Run the script with `python3 summarize_capture.py`. Expected output is a list of protocol names and integer counts. Exact numbers depend on the prepared capture. Do not treat any printed number as a verified fact about a real network. Record the tool version and the capture hash in the case notes.

### Error handling and integrity

The script will raise an error if the file is missing or not a valid capture. Catch that error in production code and log it. The script opens the file for reading only. It writes no output file. This protects the original evidence. Derived results should go to a separate working directory with a new name and its own hash.

### A second example: inventory record

Every analysis tool should produce an inventory line. The example below writes a text record to a working directory, not to the evidence location.

```python
from datetime import datetime, timezone
import hashlib

def sha256_file(path):
    h = hashlib.sha256()
    with open(path, "rb") as fh:
        for chunk in iter(lambda: fh.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

path = "prepared_lab_capture.pcap"
record = "id=NET-001\nfile={0}\nsha256={1}\nutc={2}\n".format(
    path,
    sha256_file(path),
    datetime.now(timezone.utc).isoformat(),
)
with open("evidence_inventory.txt", "a", encoding="utf-8") as out:
    out.write(record)
```

The function reads the file in chunks and computes a SHA-256 (a 256-bit cryptographic hash) value. The record includes an identifier, the file name, the hash, and the current time in Coordinated Universal Time. The file opens in append mode so earlier records remain. In a real case, the time should come from a trusted source and the record should be written to a controlled location.

### Limitations

The scripts count layers, not sessions. They ignore VLAN tags and IPv6. They do not check for malformed packets. They are suitable for a first pass on a lab capture only.

> [!note]+ Validation status
>
> Python examples: NOT_TESTED. Illustrative output only. No real capture was analyzed for this note.

## Advanced Analysis

### Automation

Large investigations automate the first pass. A script can list conversations, count protocols, and flag unusual ports. The analyst then reviews the flags. Automation reduces repetitive work but does not replace judgment. Every automated result needs a human check.

A good automation pipeline has stages. The first stage reads the evidence and records hashes. The second stage decodes protocols and writes structured data. The third stage applies detection rules. The fourth stage produces a review queue. Each stage writes its own output so results can be reproduced.

### Common mistakes and misconceptions

Students often make the same errors.

- Treating an IP address as a person.
- Assuming time is correct without checking timezones.
- Believing that no packet means no activity.
- Reading a display filter as if it were a capture filter.
- Reporting a tool's default label as a verified protocol.
- Ignoring packets that the sensor dropped.

Each error has a fix. Record attribution limits. Check clocks. Document sensor coverage. Use the correct filter type. Verify protocol labels. Read capture statistics. These habits turn a rough analysis into a defensible one.

### Timelines and correlation

Advanced work builds a timeline from packet timestamps, flow times, and log times. All times must be converted to a common timezone, usually Coordinated Universal Time. Clock drift between sensors must be estimated and recorded. A timeline that ignores drift can order events incorrectly. See [[Network-Timeline-Analysis]].

### Encrypted and cloud evidence

Encryption limits payload analysis. Metadata remains useful. Server name indication, certificates, and packet sizes can still support conclusions. Cloud services add another layer. Traffic to a cloud provider may represent many tenants behind one address. The investigator must rely on provider logs for attribution. See [[Encrypted-Traffic-Analysis]] and [[HTTPS-and-TLS-Analysis]].

### Anti-forensic indicators

An adversary may try to reduce evidence. Common indicators include fragmented traffic, unusual tunneling protocols, short-lived connections, and encryption that hides payloads. These indicators do not prove intent. They guide further questions. See [[DNS-Tunneling-Indicators]] and [[Data-Exfiltration-Indicators]].

### Large-scale processing

Big networks produce large captures. Investigators use distributed storage and parallel analysis. They sample traffic or rely on flows to reduce volume. Sampling must be documented because it changes what conclusions are possible. A sampled capture cannot prove that an event did not happen.

### Research and emerging techniques

The field changes as protocols change. New transport protocols, such as QUIC (a modern transport protocol built on UDP), change what metadata is visible. Investigators must update their methods and cite current specifications. Test every new tool against a synthetic capture before using it on case evidence.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on network forensics, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For Introduction to Network Forensics, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For Introduction to Network Forensics, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider Introduction to Network Forensics. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For network forensics, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For network forensics, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When network forensics has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

### Uncertainty and confidence

Uncertainty is a normal part of forensic work. It comes from missing packets, clock drift, incomplete logs, and encryption. The investigator states uncertainty directly. Vague words such as probably should be replaced with a clear statement of what is known and what is not. Confidence is expressed in words, not in invented percentages.

A useful phrase is "the evidence supports" followed by the exact claim. Another is "the evidence does not distinguish between." These phrases are precise. They tell the reader the strength of the finding without exaggeration.

### Reporting to a decision maker

The report leads with the findings and their limits. It then explains the evidence and the method. Technical detail belongs in an appendix. A decision maker needs to know what happened, how strongly the evidence supports it, and what remains unknown. The report never hides a gap. A clearly stated gap is more useful than an unsupported certainty.

Write short sentences and define each abbreviation at first use. Use the same term for the same object throughout the report. A reader should not have to guess whether two labels mean the same thing. Consistency is part of clarity.

### Reproducibility

Another examiner should be able to repeat the work. The report records tool names, versions, commands, filters, and settings. For code, the exact script belongs in an appendix. For graphical work, the steps and settings are described. Reproducibility turns a personal result into a defensible finding.

### Ethics and duty

An investigator has a duty to be accurate and fair. This duty continues when the evidence points somewhere unexpected. The examiner does not reshape findings to please a client or an employer. They report what the evidence supports and stop where it ends. Privacy also matters. Reports include only what is relevant to the authorized question.

### Final checks before reporting

Before a report is issued, the examiner runs a short checklist. Are all hashes verified? Are all timezone conversions recorded? Are observations separated from interpretations? Are alternatives listed? Are tool versions present? Are gaps stated? A yes to each question means the report is ready. A no means the report needs work.

## Summary

Network forensics preserves and examines network evidence. It starts with authorization, protects integrity, and separates observation from interpretation. The rest of this module builds the skills needed to capture, parse, reconstruct, and report on network activity. Always work on verified copies and state the limits of each finding.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-61 Revision 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. 2012. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [libpcap and tcpdump](https://www.tcpdump.org/) — The Tcpdump Group. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [RFC 791, Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF. 1981. Accessed 2026-11-27.
- [RFC 768, User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF. 1980. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
