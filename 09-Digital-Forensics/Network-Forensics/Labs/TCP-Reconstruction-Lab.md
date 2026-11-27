---
title: TCP Reconstruction Lab
aliases:
  - TCP Session Reconstruction Lab
tags:
  - digital-forensics
  - network-forensics
  - lab
  - tcp
type: lab
category: network-forensics
difficulty: intermediate
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TCP Reconstruction Lab

> [!info]+ Key idea
>
> In this lab you reconstruct a TCP (Transmission Control Protocol) conversation from a controlled capture. You will trace the handshake, follow sequence numbers, identify retransmissions, and explain why a reconstructed stream is a derived artifact with limits.

## Lab Title

TCP Reconstruction Lab: following a complete TCP conversation from handshake to teardown in an isolated capture.


## Objective

The objective of this lab is to practice tcp reconstruction on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate to advanced. You should understand IP (Internet Protocol) addressing and the purpose of ports before starting. The lab introduces sequence numbers, acknowledgements, and stream reassembly in a controlled setting where the expected traffic is known.

## Estimated Completion Time

Three to four hours. Budget 30 minutes for setup, 45 minutes for generating and preserving the capture, 90 minutes for reconstruction, 45 minutes for reporting, and 30 minutes for validation and cleanup.

## Learning Objectives

After completing this lab you can:

1. Identify the three-way handshake and the teardown of a TCP connection.
2. Explain how sequence and acknowledgement numbers support reliability.
3. Follow a TCP stream in Wireshark and describe the exchange in order.
4. Recognise a retransmission and a duplicate acknowledgement in a capture.
5. Extract a transferred object into a separate derived directory.
6. Use TShark to list the flags and sequence numbers of one stream.
7. Distinguish an observed packet from an inferred application event.
8. State why a partial capture limits reconstruction.


## Prerequisites

Basic TCP/IP and packet concepts. Read the packet capture notes in `Network-Forensics/` before starting.

## Background Scenario

A training exercise asks you to examine a short web download between two laboratory machines. The client requests a small text file from a local HTTP (Hypertext Transfer Protocol) server. Because the file is split across several TCP segments, the conversation must be reassembled before the content can be read. Your task is to document the session structure and the reconstructed content, and to explain what the reconstruction does not prove. There is no real user and no real incident.

## Evidence Description

The evidence is a synthetic PCAP (Packet Capture) file produced on a host-only virtual network. It contains one primary TCP conversation carrying an HTTP request and response, plus the address resolution and name resolution traffic that accompanies it. The response body is small and known to you because you created it. The capture begins before the handshake and ends after the connection closes.

The file is deliberately small so that every frame can be inspected. Its timestamps come from the capture host clock. The addresses are documentation values that cannot route on the public internet. The capture is complete for the lab but does not represent a real network with congestion or loss.

## Evidence Identifiers

Assign identifiers before the exercise. Replace placeholder hash values with your own measurements.

| Identifier | Item | Source | Hash algorithm | Hash value |
|---|---|---|---|---|
| NET-TCP-001 | Original capture | Sensor VM, host-only interface | SHA-256 | to be recorded by learner |
| NET-TCP-001-WC | Verified working copy | Copy of NET-TCP-001 | SHA-256 | must equal NET-TCP-001 |
| NET-TCP-DER-01 | Follow-stream text export | Derived from working copy | SHA-256 | to be recorded by learner |
| NET-TCP-DER-02 | Extracted transferred file | Derived from working copy | SHA-256 | to be recorded by learner |

Record the collector, capture start and stop times, timezone, tool name, and version. A matching hash supports integrity. It does not prove authenticity or correct collection.

## Authorization and Scope

Use only virtual machines you control on a host-only network with no production route. Do not capture traffic on a shared network. Do not send packets to any system outside the lab. The scope is the two laboratory machines and their traffic during the exercise window. If the virtual network unexpectedly gains an internet route, stop the exercise.

> [!warning]+ Collection caution
>
> A capture on a network you do not own may be unlawful. Verify the host-only setting before starting tcpdump or any other capture tool.

## Required Software

- Two virtual machines on a host-only network, one client and one server.
- tcpdump or Wireshark on a sensor connected to the lab network.
- Wireshark for follow-stream and protocol inspection.
- TShark for flag and sequence extraction.
- Python 3 with a simple built-in HTTP server and a client script.
- A hashing utility such as `sha256sum` or PowerShell `Get-FileHash`.

## Tool Versions

Record actual versions on the day of the exercise. The table is a planning baseline, not a statement of current releases.

| Tool | Baseline for planning | Verification command |
|---|---|---|
| Wireshark | 4.x | `wireshark -v` |
| TShark | 4.x | `tshark -v` |
| tcpdump | 4.99.x | `tcpdump --version` |
| Python | 3.11 or later | `python3 --version` |
| Operating system | Ubuntu 24.04 or similar | `cat /etc/os-release` |

## Lab Architecture

The client and server share a host-only virtual network. The sensor observes the same network and writes a capture file. The analysis machine reads a working copy. The file you created on the server is the ground truth for comparison with the reconstructed stream.

```mermaid
flowchart TD
  A["Client VM 192.0.2.10"] --> B["Host-only virtual network"]
  B --> C["Server VM 198.51.100.20 with test file"]
  B --> D["Sensor capture interface"]
  D --> E["NET-TCP-001 PCAP"]
  E --> F["Working copy NET-TCP-001-WC"]
  F --> G["Follow TCP Stream"]
  F --> H["TShark flag extraction"]
  G --> I["Derived stream text"]
  H --> J["Derived flag table"]
```

The diagram shows that both reconstruction paths read the working copy. The derived stream text and the flag table are separate artifacts. Neither is the original evidence.

## Dataset Source

Generate the dataset yourself. Create a small plain-text file on the server with known content. Start an HTTP server on the server VM. Start a capture on the sensor with a full snap length and no capture filter. From the client, download the file once with a standard HTTP client. Stop the capture after the connection closes.

Because the file content is known, you can compare the reconstructed bytes with the source file. This comparison is the ground-truth check that makes the lab useful. If you use a public capture instead, select one with a documented TCP session and record its source and licence exactly. Do not assume a public capture is free to redistribute.

## Dataset Licensing Information

The dataset you generate has no third-party licence. You created the file and the traffic, so you may use it for teaching subject to your organisation's rules. Public TCP captures from sources such as Digital Corpora or NIST CFReDS carry their own conditions. Some are offered for research use and some restrict redistribution. Verify the licence on the source page on the day of use and record a link or the licence text. Never include real private data in the test file.

## Setup Instructions

1. Build a host-only virtual network and confirm it has no internet route.
2. Assign the client address `192.0.2.10` and the server address `198.51.100.20` within the lab design.
3. Create a small file named `lab-note.txt` on the server with a few lines of plain ASCII (American Standard Code for Information Interchange) text.
4. Start the built-in HTTP server on the server VM on a lab port.
5. Create `case02/evidence`, `case02/derived`, and `case02/notes` on the analysis machine.
6. Identify the sensor interface with `tcpdump -D` and record its name.
7. Confirm connectivity with one `ping` before capturing.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Capture only on the isolated lab segment. Do not sniff production traffic.

## Evidence Preservation Instructions

Stop all writes to the capture file, then compute its SHA-256 value and record the identifier, source, collector, time, timezone, method, tool, version, and hash. Set the original read-only. Copy it to `NET-TCP-001-WC` and verify that the copy hash matches. Store the original in the evidence directory and the copy in the derived directory. Record every transfer. From this point, open only the working copy. A matching hash supports integrity but does not prove authenticity or correct collection.

## Step-by-Step Procedure

1. Start the capture on the sensor with full snap length and no filter.
2. Download `lab-note.txt` from the client to the client's local directory.
3. Wait for the client to finish, then stop the capture cleanly.
4. Hash the original, create and verify the working copy, and log both.
5. Open the working copy in Wireshark and apply the filter `tcp`.
6. Identify the SYN (synchronise), SYN-ACK (synchronise acknowledgement), and ACK (acknowledgement) frames of the handshake. Record their numbers and sequence values.
7. Apply `tcp.stream eq 0` to isolate the conversation.
8. Use Follow TCP Stream to read the request and response in order.
9. Save the stream text to `NET-TCP-DER-01` in the derived directory.
10. Use File > Export Objects > HTTP to save the transferred file as `NET-TCP-DER-02`.
11. Compare `NET-TCP-DER-02` byte for byte with the original server file.
12. Use TShark to list flags and sequence numbers for the same stream.
13. Look for a retransmission or duplicate acknowledgement. If none occurred, record that fact.
14. Write a finding that separates observation, interpretation, and assumption.

## Commands and Code

Start the capture. Administrative privileges are needed on the sensor.

```bash
sudo tcpdump -i eth0 -nn -s 0 -w case02/evidence/NET-TCP-001.pcap
```

Purpose: acquire a full-packet capture without a filter. `-s 0` keeps payloads; `-nn` avoids name resolution. Expected output: a startup line and a packet count at stop. Illustrative and `NOT_TESTED`.

Download the test file using Python standard library.

```python
import urllib.request

url = "http://198.51.100.20:8000/lab-note.txt"
with urllib.request.urlopen(url, timeout=5) as response:
    data = response.read()
open("lab-note-downloaded.txt", "wb").write(data)
print("bytes:", len(data))
```

Objective: produce one HTTP transaction carrying a known file. Dependencies: Python 3 standard library. Expected output: one line with the byte count. Interpretation: the byte count should equal the server file size. Limitations: the client may make extra connections for other resources; use a plain file and no browser to avoid this.

Extract flag and sequence data with TShark.

```bash
tshark -r case02/derived/NET-TCP-001-WC.pcap -Y "tcp.stream eq 0" -T fields -e frame.number -e frame.time_epoch -e tcp.flags -e tcp.seq -e tcp.ack -E separator=, > case02/derived/tcp-flags.csv
```

Purpose: build a table of frame number, time, flags, sequence, and acknowledgement for one stream. Expected output: one row per segment. Interpretation: the first rows should show SYN, then SYN-ACK, then ACK. Errors: an empty file means the stream number is wrong. Limitations: sequence values are relative or absolute depending on TShark settings; record which form you used.

Compare the extracted file with the source.

```bash
sha256sum case02/derived/NET-TCP-DER-02.txt
sha256sum /path/to/server/lab-note.txt
```

Purpose: verify that the reconstructed bytes match the file you created. Expected output: two identical hashes. Interpretation: a match supports the conclusion that reassembly preserved the payload. Limitations: a match does not prove that the capture was complete or authentic.

## Expected Output

You should produce artifacts with these properties. No specific packet values are asserted because the traffic was not captured for this note; any example rows are illustrative and labelled `NOT_TESTED`.

| Artifact | Expected content | Validation |
|---|---|---|
| Original PCAP | Handshake, data segments, teardown | Frame count nonzero, hash logged |
| Working copy | Byte-for-byte copy | Hash matches original |
| Follow-stream text | One request and one response | Readable order |
| Extracted file | Same bytes as server file | Hashes match |
| Flag table | Sequence of flags and sequence numbers | Starts with SYN, SYN-ACK, ACK |

Illustrative flag row: `4,1764234001.20,0x002,0,0`. This is a format example only and must not be reported as captured data.

## Technical Explanation

TCP is a reliable transport protocol. Before data flows, the client sends a segment with the SYN flag set and an initial sequence number. The server replies with SYN and ACK flags set, acknowledging the client's number and supplying its own. The client sends an ACK to complete the handshake. Each subsequent segment carries a sequence number for the data it begins and an acknowledgement for the next byte the receiver expects.

Reliability comes from retransmission. If a segment is lost, the receiver repeats its acknowledgement for the missing bytes, and the sender retransmits. In Wireshark a retransmission is shown by a label and by the same sequence number appearing twice. A duplicate acknowledgement appears when the receiver acknowledges the same next byte more than once. These are observations about the stream.

Follow TCP Stream uses sequence numbers to place segments in order and removes the headers. It produces a derived text view, not new evidence. Export Objects uses protocol metadata to locate the boundaries of a transferred object. Both operations depend on a capture that contains the relevant segments. If the capture begins after the handshake or drops a middle segment, reconstruction may be incomplete or impossible.

A useful detail is the distinction between raw and relative sequence numbers. Wireshark may display relative numbers that start at zero for readability. TShark can display either form depending on settings. If you compare values across the two tools, record which form each uses. A mismatch in form can look like a missing segment when it is only a display choice. This is a small example of a larger rule: document the tool setting, not just the observed value.

## Evidence Interpretation

An observation is a decoded fact, such as a segment with the SYN flag and sequence number X. An interpretation is a statement such as "the client initiated a connection". An assumption would be "a particular person initiated it". Record the three separately.

Supported conclusions include the order of flags, the number of data segments, the count of retransmissions if any, and the byte-for-byte match between the reconstructed file and the source. Unsupported conclusions include who downloaded the file, why it was downloaded, and whether other downloads occurred outside the window. The ground truth in this lab lets you check your method, but a real case rarely offers that luxury.

When you write the finding, keep the evidence identifier next to each claim. A sentence such as "frame 6 carried the first data segment" lets a reviewer find the frame in the working copy. A sentence such as "the user opened the file" cannot be checked in the capture and should be removed unless another source supports it. This habit is the practical difference between a forensic report and a narrative.

## Alternative Explanations

A retransmission may indicate network loss, a delayed acknowledgement, or capture timestamp distortion. A connection reset may indicate an application error, a firewall, or a deliberate termination. A missing handshake may indicate that the capture started late, not that no handshake occurred. A mismatched reconstructed file may indicate a partial capture, a server that changed the file, or an error in the export step.

For each pattern, list the alternatives and identify what would distinguish them. In this lab the generation script and the source file provide the answer. In a real investigation you would need endpoint logs, application records, or a second capture point.

Consider the specific case of a file that reconstructs correctly except for one missing line. One explanation is that a segment was dropped during acquisition. A second is that the server sent the file in two versions and you captured the change. A third is that the export tool stopped at a content boundary. The packet trace can partially separate these: check the sequence numbers for a gap, check the response length, and repeat the export with a different tool. If the gap remains unexplained, report the incomplete reconstruction plainly rather than filling it with an assumption.

## Validation Procedure

1. Confirm the working copy hash matches the original.
2. Confirm the flag table begins with SYN, SYN-ACK, and ACK in that order.
3. Confirm the sequence numbers increase by the length of the preceding data.
4. Confirm the follow-stream text contains exactly one request and one response.
5. Confirm the extracted file hash equals the server source file hash.
6. Confirm every derived file is hashed and logged.
7. Confirm the original remains read-only and unchanged.
8. Repeat the TShark command from your notes and compare the row count.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The capture is synthetic and the traffic is unencrypted. Real HTTP traffic often uses TLS (Transport Layer Security), which prevents payload reconstruction without keys. The lab network has no congestion, so retransmissions must be induced deliberately if you want to study them. The capture clock may drift relative to other hosts. The conversation is short, so it does not test long session handling. A partial capture would break reconstruction, and the lab does not automatically test that condition.


## Troubleshooting

If the capture is empty, check the capture filter and interface. Packet truncation limits reconstruction; record the snap length. Encrypted payloads cannot be read; use metadata and endpoint logs instead.

## Cleanup Instructions

Stop the HTTP server and client processes. Keep the original capture and hash record. Keep derived artifacts in the derived directory with their hashes. You may remove the downloaded copy from the client once the comparison is recorded. If the lab is no longer needed, archive the case directory and remove the virtual machines after recording disposal. Do not transfer lab traffic to a production network.

## Review Questions

1. What are the flags in the three-way handshake and in what order do they appear?
2. How do sequence and acknowledgement numbers make TCP reliable?
3. Why is a follow-stream view a derived artifact rather than primary evidence?
4. What evidence would distinguish a retransmission from a duplicate acknowledgement?
5. Why must the capture include the handshake for clean reconstruction?
6. What does a byte-for-byte hash match between extracted and source files establish?
7. Give two alternative explanations for a connection reset.
8. Why can the capture not prove who downloaded the file?
9. How would encryption change this lab?
10. What would you do if the stream number in TShark returned no frames?

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project. Accessed 2026-11-27.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
