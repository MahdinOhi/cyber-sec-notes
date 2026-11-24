---
title: Network Forensics with Packets
aliases:
  - Network Forensics
  - PCAP Evidence
  - Capture File Forensics
tags:
  - packet-analysis
  - forensics
  - evidence
  - incident-response
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Network Forensics with Packets

> [!info]+ Key idea
>
> Network forensics uses captured packets as evidence to reconstruct what happened, when it happened, and who was involved. A packet capture is a rich but fragile source: it records conversations, timestamps, and transferred data, yet it can be incomplete, misleading, or easily altered. Handling it as evidence means preserving integrity, documenting every step, and stating limits honestly.

## What makes a capture evidence

A capture becomes evidence when it is collected and handled in a way that supports its use in an investigation or legal process. The data itself is the same bytes an analyst explores interactively, but the handling changes. Key properties of good digital evidence are that it is authentic, meaning it is what it claims to be; reliable, meaning the collection process did not alter it; and complete, meaning the gaps are understood and documented.

A packet capture can answer distinctive questions that other evidence cannot. It can show the exact bytes sent by an attacker, reveal the timing of a command-and-control beacon, and allow reconstruction of a file that was downloaded. It often survives when host logs have been deleted, because network traffic may be recorded at a separate monitoring point. At the same time, a capture may miss traffic because of capture loss described in [[Packet-Capture-Linux]], and it may contain encrypted payloads that cannot be read, as discussed in [[TLS-Packet]].

> [!note]+ Relationship to digital forensics
>
> This note focuses on the packet-specific parts of forensics. General forensic principles, imaging, file systems, and legal process are in the digital forensics domain at `09-Digital-Forensics/`. Incident response workflow is in `08-Penetration-Testing/` and `12-Security-Standards-and-Frameworks/`.

## The forensic workflow

A repeatable workflow protects the evidence and the investigation.

1. Identify the sources. Decide which captures, flow records, and logs may contain relevant evidence.
2. Preserve. Make a working copy and compute cryptographic hashes of the original before any analysis.
3. Collect context. Record the capture point, interface, time zone, tool versions, and the reason the capture exists.
4. Examine. Analyse the working copy, never the original, using documented tools and filters.
5. Reconstruct. Build timelines, conversations, and transferred objects from the packets.
6. Correlate. Compare with other evidence such as firewall logs, DNS logs, and endpoint telemetry.
7. Report. State findings with supporting packet numbers and timestamps, and state limitations explicitly.

```mermaid
flowchart TD
    IDENT["Identify capture and log sources"]
    PRESERVE["Hash the original and make a working copy"]
    CONTEXT["Record capture point time zone and tool versions"]
    EXAMINE["Analyse the working copy only"]
    REBUILD["Build timelines conversations and objects"]
    CORRELATE["Compare with other evidence sources"]
    REPORT["Write a report with findings and limitations"]
    IDENT --> PRESERVE
    PRESERVE --> CONTEXT
    CONTEXT --> EXAMINE
    EXAMINE --> REBUILD
    REBUILD --> CORRELATE
    CORRELATE --> REPORT
```

The diagram emphasises that analysis never touches the original. This is the same principle used in disk forensics, applied to a capture file.

## Preservation and chain of custody

The first practical step is to protect the original file. Compute a cryptographic hash, such as SHA-256, and record it. Copy the file to a controlled location, and compute the hash of the copy to confirm it matches. Record who collected the file, when, from where, and why. Every transfer should be logged. This record is the chain of custody.

```bash
# Compute a SHA-256 hash of a capture file
sha256sum evidence.pcap

# Make a bit-identical working copy
cp evidence.pcap working.pcap

# Verify the copy matches the original
sha256sum evidence.pcap working.pcap

# Record file metadata including size and timestamps
stat evidence.pcap
```

`sha256sum` prints the hash and file name. `cp` makes a copy, and running `sha256sum` on both confirms they match. `stat` shows size and timestamps, which should be recorded in the evidence log. On Windows, `Get-FileHash` provides the equivalent hash function. Store the original on read-only media where possible and restrict access.

> [!important]+ Never analyse the original
>
> Analysis tools can write to files, update preferences, or inadvertently modify metadata. Always work on a verified copy. If a finding is important, repeat the analysis on a fresh copy from the original and confirm the hash again before reporting.

## Understanding timestamps

Time is the backbone of a forensic timeline. A capture records a timestamp for each frame, usually when the kernel delivered it to the capture library, as noted in [[Packet-Capture-Linux]]. The analyser's own clock may differ from the clocks of the hosts in the capture. Time zones must be stated: a timestamp in UTC and one in local time can differ by hours.

Application-level timestamps may also appear inside payloads, such as HTTP Date headers or log entries sent over syslog. These can help align the capture with other records. When building a timeline, choose one reference clock, convert all times to it, and document the conversion. Precision matters too: some capture formats store microseconds, others nanoseconds, as described in [[PCAP-Analysis]].

> [!warning]+ Clock skew is real
>
> Virtual machines and hosts with unreliable clocks can drift significantly. If two hosts disagree by minutes, an event sequence may appear impossible. Record the clock source and any synchronisation method, and avoid drawing conclusions that depend on sub-second ordering unless you can verify the clocks.

## Reconstructing conversations

An analyst rarely reads packets in isolation. Reassembly turns many packets into the conversation an application saw.

For TCP, use Wireshark's Follow TCP Stream feature or tshark's stream statistics. This reassembles segments into a bidirectional stream, reordering by sequence number and handling retransmissions. It is the basis for reading an HTTP exchange, an SSH session, or a chat conversation, described in [[TCP-Packet]] and [[HTTP-Packet]].

For UDP, there is no sequence numbering, so reassembly is based on endpoints and time. DNS and DHCP transactions are grouped by transaction ID, as explained in [[DNS-Packet]] and [[DHCP-Packet]].

The following commands help reconstruct conversations from a capture.

```bash
# List TCP conversations with addresses, ports, packets and bytes
tshark -r evidence.pcap -q -z conv,tcp

# Reassemble a TCP stream as ASCII text, stream index 0
tshark -r evidence.pcap -q -z follow,tcp,ascii,0

# List DNS conversations by endpoint pair
tshark -r evidence.pcap -q -z conv,udp
```

`tshark -z conv,tcp` prints a table of TCP conversations sorted by traffic, which identifies the important pairs. `follow,tcp,ascii,0` prints the reassembled content of stream number 0; the stream index comes from the conversation view or from the `tcp.stream` field. `conv,udp` helps locate DNS and DHCP exchanges. Exact output depends on the capture, so treat any example as illustrative.

## Extracting transferred objects

Packets may contain entire files. Wireshark can export objects from protocols such as HTTP, allowing an analyst to recover a downloaded executable or web page. The extracted object should be hashed and treated as its own piece of evidence. Its hash can be compared with threat intelligence or with a copy found on disk.

Carving is the more general practice of extracting data from raw payloads when the protocol is unknown or the file is split across packets. It relies on file signatures, which are characteristic byte sequences at the start of a file. Carving from network traffic is less reliable than carving from disk because the capture may be truncated or missing packets, as discussed in [[PCAP-Analysis]].

```python
import dpkt
import hashlib

with open("evidence.pcap", "rb") as fh:
    for ts, buf in dpkt.pcap.Reader(fh):
        eth = dpkt.ethernet.Ethernet(buf)
        if isinstance(eth.data, dpkt.ip.IP) and eth.data.p == 6:
            tcp = eth.data.data
            payload = bytes(tcp.data) if tcp.data else b""
            if payload[:2] == b"MZ":
                digest = hashlib.sha256(payload).hexdigest()
                print(f"PE-like payload at {ts}, sha256 {digest}")
```

This dpkt script looks for the MZ magic bytes that begin a Windows PE executable in a TCP payload and computes a SHA-256 hash. It is deliberately simple: it will miss a file split across segments and may match data that is not a complete executable. A real investigation uses proper stream reassembly and validates the file type. The point is to show the forensic idea of identifying and hashing an object, which is expanded in [[Packet-Analysis-Automation]].

> [!note]+ Label recovered objects carefully
>
> A hash of a partial or reassembled payload is not necessarily the hash of the original file. State exactly what was hashed, how it was extracted, and what is known about completeness. Overstating this is a common error in reports.

## Building a timeline

A timeline places events in order with their sources. Start with the capture's own frame times and add derived events: connection starts, DNS queries, HTTP requests, file transfers, and authentication attempts. Convert all times to a common reference and include the timezone in the heading.

A useful timeline has columns for time, source, event, evidence reference, and confidence. The evidence reference is a packet number or a field value that another analyst can find. Confidence expresses whether the event is directly observed or inferred. For example, a SYN packet is directly observed, while "the host was scanning" is an inference from many SYNs.

```bash
# Print selected fields with relative timestamps for a timeline
tshark -r evidence.pcap -T fields -e frame.time -e ip.src -e ip.dst -e _ws.col.Protocol -e _ws.col.Info | head -n 40
```

`-T fields` with `-e frame.time` prints absolute timestamps, and `_ws.col.Protocol` and `_ws.col.Info` reproduce the columns seen in Wireshark. The output can be redirected to a file and combined with log data in a spreadsheet. Field names depend on the Wireshark version, so verify them with a test capture.

## Correlation with other evidence

Packets are one source among many. Firewall logs can confirm whether a connection was allowed. DNS logs can show queries outside the capture window. Endpoint logs can show which process opened a connection. Proxy logs can identify the user account behind an HTTP request. Correlation increases confidence and fills gaps when the capture is incomplete.

A strong correlation exercise asks the same question of several sources. If a capture shows a download at 10:15 and the endpoint shows a browser process writing a matching file at 10:15, the finding is much stronger than either source alone. Disagreement is equally informative: it may reveal clock skew, capture loss, or a host that is lying in its logs.

> [!warning]+ Authorized investigations only
>
> Perform forensic exercises on captures you generated in a lab or on prepared evidence provided for training. Never examine real users' communications without proper authority, never publish captured credentials or personal data, and never alter evidence. Store captures encrypted and restrict access. Apply the same care to reported findings, because a careless report can harm innocent people.

## Reporting findings

A forensic report states what was found, how it was found, and how much confidence to place in it. Each significant finding should include a timestamp, the packet numbers or fields that support it, the tool and filter used, and an interpretation. Limitations section must mention capture loss, encryption, clock uncertainty, and any missing data.

Avoid saying that a capture proves who performed an action. It shows that packets with certain properties were observed at a capture point. Attribution to a person requires additional evidence. This precision is what makes a report credible.

Recommendations should be specific and tied to the findings. If a cleartext credential was observed, recommend enabling encryption and rotating the exposed credential. If a scan was seen, recommend reviewing firewall rules and adding detection. Remediation and detection are covered in [[Anomaly-Detection-Packets]] and the relevant protocol notes.

## Advanced considerations

Encrypted traffic limits what forensics can recover. With TLS 1.3, even certificate details are hidden from a passive observer, as described in [[TLS-Packet]]. Investigators then work with metadata: destinations, timing, packet sizes, and volumes. Traffic analysis can still reveal beaconing or exfiltration patterns but cannot show the content. Access to endpoint telemetry becomes essential.

Large investigations may involve many capture files from multiple points. Merging and de-duplicating them requires care because the same packet may appear at several capture points with different timestamps. Tools such as mergecap and editcap help, and their use is described in [[PCAP-Analysis]]. De-duplication should be documented because it changes counts and timelines.

Legal requirements vary by jurisdiction and by context. A capture collected for internal troubleshooting may not meet the standard required in court. If litigation is possible, involve legal counsel early and follow the organisation's evidence policy. This note describes technical practice, not legal advice.

## Common mistakes and misconceptions

The first mistake is analysing the original evidence file. Tools can change metadata or write to the file, and an altered original is no longer credible evidence. Always hash the original, work on a verified copy, and re-hash when the work is done. This is the rule described at the start of this note and it is worth repeating because it is easy to skip under time pressure.

A second mistake is assuming that the capture contains everything that happened. Capture loss, filters, and the physical placement of the monitoring point all create blind spots. A missing packet may be missing because the disk was full, not because the attacker avoided it. State the known gaps in the report rather than letting a reader assume completeness.

A third mistake is treating every decoded field as fact. A field is a claim about bytes at a known offset, and malformed packets, encryption, or a wrong dissector can make the claim wrong. When a finding matters, verify the raw bytes and, where possible, confirm against a second source such as a firewall log.

A fourth mistake is overstating attribution. A capture shows that packets with certain properties were observed at a capture point. It does not, on its own, identify the person who sent them. NAT, spoofing, stolen credentials, and shared hosts all break the chain between an address and a human. Say what was observed and what additional evidence would be needed to go further.

A fifth mistake is ignoring time zone and clock accuracy. A timeline that mixes UTC and local time, or that trusts an unsynchronised virtual machine clock, can place events in the wrong order. Choose one reference, convert explicitly, and document the conversion.

Finally, do not confuse a hash of an extracted object with a hash of the original file. A payload reassembled from a capture may be incomplete or modified in transit, so its hash may not match any known sample. State exactly what was hashed and how it was obtained, as discussed in the object extraction section above.

## Where to go next

Read [[PCAP-Analysis]] for file formats and tools, [[Packet-Capture-Linux]] for how capture loss happens, [[Anomaly-Detection-Packets]] for the detection side, and [[Packet-Analysis-Automation]] for scripting. General forensic method is in `09-Digital-Forensics/` and incident response in `08-Penetration-Testing/`.

## References

- [NIST Special Publication 800-61 Rev. 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST, 2012. Accessed 2026-11-25.
- [NIST Special Publication 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST, 2006. Accessed 2026-11-25.
- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — IETF, 2002. Accessed 2026-11-25.
- [Wireshark User Guide: Exporting Objects](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvancedExportObjects.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
- [SANS: Network Forensics](https://www.sans.org/) — SANS Institute, current. Accessed 2026-11-25.
