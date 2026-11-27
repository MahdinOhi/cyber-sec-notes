---
title: PCAP Analysis Lab
aliases:
  - Packet Capture Analysis Lab
tags:
  - digital-forensics
  - network-forensics
  - lab
  - pcap
type: lab
category: network-forensics
difficulty: intermediate
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# PCAP Analysis Lab

> [!info]+ Key idea
>
> In this lab you acquire a small capture on an isolated network, preserve it as evidence, and analyse a working copy with Wireshark and TShark. You will record observations separately from interpretations and produce a short finding that states what the capture does and does not prove.

## Lab Title

PCAP Analysis Lab: acquisition, preservation, and first-pass examination of a packet capture generated in an isolated laboratory network.


## Objective

The objective of this lab is to practice pcap analysis on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You need basic familiarity with the command line, IP (Internet Protocol) addressing, and TCP (Transmission Control Protocol). No prior forensic case experience is assumed. The main challenge is disciplined documentation, not technical complexity.

## Estimated Completion Time

Three to four hours. Allow 30 minutes for setup, 45 minutes for acquisition and hashing, 90 minutes for analysis, 45 minutes for reporting, and 30 minutes for validation and cleanup. A slower workstation may add time when opening the capture in a graphical tool.

## Learning Objectives

After completing this lab you can:

1. Generate a small, known capture on an isolated network without touching production systems.
2. Record an evidence identifier, source, collector, time, timezone, acquisition method, and tool version.
3. Compute and verify a SHA-256 (Secure Hash Algorithm 256-bit) value for a capture file.
4. Open a working copy in Wireshark and describe the protocol layers in a frame.
5. Use display filters to select traffic without modifying the file.
6. Use TShark to produce a repeatable field extraction.
7. Separate observation, interpretation, and assumption in a written finding.
8. State at least three limitations of a small synthetic capture.


## Prerequisites

Basic TCP/IP and packet concepts. Read the packet capture notes in `Network-Forensics/` before starting.

## Background Scenario

A training organisation asks you to examine a network capture from a disposable laboratory segment. The segment contains two virtual machines and no connection to the internet or to the corporate network. One machine is a client and the other is a simple web server. A short scripted exercise generates web requests and DNS (Domain Name System) lookups between them. Your task is to produce a first-pass report that describes what the capture shows and what it cannot show. There is no real user data and no real incident. The exercise tests your method, not your ability to find an attacker.

## Evidence Description

The primary evidence is one PCAP (Packet Capture) file generated during the exercise. It contains Ethernet frames carrying IP packets, which in turn carry TCP segments and UDP (User Datagram Protocol) datagrams. The capture includes a TCP handshake, HTTP (Hypertext Transfer Protocol) requests and responses, and DNS queries and replies. It is small enough to open quickly but rich enough to practise filtering.

The file is synthetic. Every address and name belongs to documentation or private ranges. The timestamps are the real times of the laboratory exercise, recorded by the capture host clock. The capture window is only a few minutes. Any statement about events outside that window is unsupported.

## Evidence Identifiers

Assign identifiers before you start. Fill the hash and size fields with your own measured values; do not copy the placeholders.

| Identifier | Item | Source | Hash algorithm | Hash value |
|---|---|---|---|---|
| NET-PCAP-001 | Original capture | Sensor VM, host-only interface | SHA-256 | to be recorded by learner |
| NET-PCAP-001-WC | Verified working copy | Copy of NET-PCAP-001 | SHA-256 | must equal NET-PCAP-001 |
| NET-DER-001 | DNS field extraction | Derived from working copy | SHA-256 | to be recorded by learner |
| NET-DER-002 | Filtered working capture | Derived from working copy | SHA-256 | to be recorded by learner |

Record the collector name, date, time, timezone, acquisition tool, and tool version in the evidence log. A matching hash supports integrity. It does not prove authenticity or correct collection.

## Authorization and Scope

Work only on systems you own or for which you have written permission. Use a host-only or internal virtual network with no route to the internet. Do not capture on a shared corporate segment. Do not attempt to observe traffic between other users. Do not send crafted packets outside the isolated lab. The scope of this lab is the two laboratory virtual machines and the capture file they produce. Anything outside that scope is out of bounds.

> [!warning]+ Legal boundary
>
> Capturing network traffic on a network you do not own or are not authorised to monitor may be unlawful. This lab is designed for an isolated environment. Stop if the network has an unexpected route to a production system.

## Required Software

- Two virtual machines or containers on a host-only network, one client and one server.
- A capture tool on a third interface or on the server, such as tcpdump.
- Wireshark for graphical inspection.
- TShark for scripted extraction.
- Python 3 and Scapy for generating controlled traffic.
- A hashing utility such as `sha256sum` on Linux or `Get-FileHash` in PowerShell.
- A text editor for the evidence log and the finding.

## Tool Versions

Record the exact versions on the day you run the lab. The table below gives a baseline for planning only. It is illustrative and not a claim that these versions are current.

| Tool | Baseline for planning | Verification command |
|---|---|---|
| Wireshark | 4.x | `wireshark -v` |
| TShark | 4.x | `tshark -v` |
| tcpdump | 4.99.x | `tcpdump --version` |
| Python | 3.11 or later | `python3 --version` |
| Scapy | current stable | print `scapy.__version__` |
| Operating system | Ubuntu 24.04 or similar | `cat /etc/os-release` |

## Lab Architecture

The lab uses three roles on one host-only network. A client generates requests, a server answers them, and a sensor captures traffic. The sensor sees only traffic that reaches its observation point. On a switched network the analyst would need a span port or a tap; in this lab the host-only bridge makes the traffic visible.

```mermaid
flowchart TD
  A["Client VM 192.0.2.10"] --> B["Host-only virtual network"]
  B --> C["Server VM 198.51.100.20"]
  B --> D["Sensor interface on capture host"]
  D --> E["PCAP file NET-PCAP-001"]
  E --> F["Working copy NET-PCAP-001-WC"]
  F --> G["Wireshark and TShark analysis"]
```

The diagram shows that the sensor is attached to the same virtual network as the two hosts. The PCAP file is derived from what the sensor observed. The working copy is derived from the PCAP file. All analysis reads the working copy, never the original.

## Dataset Source

You generate the dataset yourself. Use only documentation addresses from RFC 5737. Create a simple HTTP server on the server VM, a client script on the client VM, and a capture on the sensor. A minimal generation procedure is:

1. Start a Python HTTP server on the server VM bound to its lab address.
2. Start tcpdump on the sensor interface with a full snap length.
3. From the client VM, request a page from the server several times.
4. Generate a few DNS lookups for names under `example` using the lab resolver or a controlled local responder.
5. Stop the capture cleanly after the last request.

No third-party data is required. If you prefer a public capture for extra practice, use a reputable corpus such as Digital Corpora or NIST CFReDS, but check the licence at the source before downloading and record the exact dataset name and licence in your notes.

## Dataset Licensing Information

The primary dataset in this lab is generated by you, so there is no third-party licence to honour. You may keep, modify, and share it subject to your own organisation's rules. Any public dataset you add has its own terms. Digital Corpora and NIST CFReDS publish dataset-specific conditions; some files are released for research use and some carry redistribution limits. Verify the licence on the source page on the day you use the data, record the licence text or a link, and do not assume that a file is free to redistribute. Never place real private personal data in the lab.

## Setup Instructions

1. Create a host-only virtual network and attach the client, server, and sensor to it.
2. Assign the client address `192.0.2.10/24` and the server address `198.51.100.20/24` from documentation and private ranges as appropriate to your virtual network design. Confirm that no route to the internet exists.
3. Install the tools listed in Required Software on the appropriate machines.
4. Create the directory structure `case01/evidence`, `case01/derived`, and `case01/notes`.
5. On the server VM, start a simple HTTP server on a lab port.
6. On the sensor, confirm the interface name with `tcpdump -D` and note it in the log.
7. Confirm that the client can reach the server with a single `ping` before starting the capture.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Capture only on the isolated lab segment. Do not sniff production traffic.

## Evidence Preservation Instructions

Before analysis, perform these steps in order. First, confirm the original file is closed and no process is writing to it. Second, compute its SHA-256 value and record it with the evidence identifier, collector, date, time, timezone, acquisition method, tool name, and version. Third, set the original file read-only. Fourth, copy it into the working area as `NET-PCAP-001-WC` and hash the copy. Fifth, compare the two hashes. They must match. Sixth, record the storage location and every transfer. A matching hash supports integrity; it does not prove authenticity or correct collection by itself. From this point forward, open only the working copy.

## Step-by-Step Procedure

1. Start the capture on the sensor with full snap length and no capture filter.
2. From the client, request the lab page at least five times.
3. Generate at least three DNS lookups for names under `example`.
4. Stop the capture with an interrupt signal and wait for the packet count line.
5. Hash the original, set it read-only, create and hash the working copy.
6. Open the working copy in Wireshark. Record the frame count and time range from the capture file information.
7. Apply the display filter `dns` and record the query names you see.
8. Apply the display filter `http` and record the request methods and hosts.
9. Select one HTTP frame, follow the TCP stream, and record the sequence of request and response.
10. Use TShark to extract timestamps, addresses, and protocol names into a derived CSV file.
11. Hash the derived CSV and record the exact command.
12. Write a short finding with separate sections for observation, interpretation, and assumption.
13. List at least three alternative explanations for the pattern you observed.
14. Validate the work with the checks in the Validation Procedure section.

## Commands and Code

Start the capture on the sensor. This requires administrative privileges on the sensor.

```bash
sudo tcpdump -i eth0 -nn -s 0 -w case01/evidence/NET-PCAP-001.pcap
```

Purpose: acquire a full-packet capture on the lab interface. The `-nn` flag prevents name resolution, which would add unwanted traffic. `-s 0` requests full packets. Expected output: a startup line and a packet count when stopped. All commands here are illustrative and labelled `NOT_TESTED`; they were not executed in this environment.

Generate traffic from the client. The following Python script issues several HTTP requests using only the standard library.

```python
import urllib.request

for i in range(5):
    url = "http://198.51.100.20:8000/lab-page.html"
    with urllib.request.urlopen(url, timeout=5) as response:
        print(i, response.status, len(response.read()))
```

Objective: produce a small number of HTTP transactions with known content. Dependencies: Python 3 standard library. Expected output: five lines with status 200 and a byte count. Interpretation: each line corresponds to a request that should appear in the capture. Limitations: no DNS lookup occurs here; add lookups separately.

Hash and copy the evidence on the analysis machine.

```bash
sha256sum case01/evidence/NET-PCAP-001.pcap | tee case01/notes/original-hash.txt
cp case01/evidence/NET-PCAP-001.pcap case01/derived/NET-PCAP-001-WC.pcap
sha256sum case01/derived/NET-PCAP-001-WC.pcap
```

Purpose: record the original hash, create a working copy, and verify that the copy matches. Expected output: two hash values that are identical. Interpretation: a mismatch means the copy is not usable and the step must be repeated.

Extract fields with TShark.

```bash
tshark -r case01/derived/NET-PCAP-001-WC.pcap -T fields -e frame.time_epoch -e ip.src -e ip.dst -e _ws.col.Protocol -E separator=, > case01/derived/NET-DER-001-fields.csv
```

Purpose: produce a repeatable table of timestamp, source, destination, and protocol. Expected output: one comma-separated row per frame. Interpretation: the CSV is a derived artifact. Hash it and record the command in the notes.

## Expected Output

You should see the following artifacts, not specific packet values. The exact values depend on the traffic you generated, so any printed rows below are illustrative and are not captured data.

| Artifact | Expected content | Validation |
|---|---|---|
| Original PCAP | A few dozen to a few hundred frames | Hash recorded, file read-only |
| Working copy | Byte-for-byte copy of original | Hash matches original |
| Wireshark view | DNS and HTTP frames visible with filters | Filters select expected protocols |
| Field CSV | One row per frame with four columns | Row count near frame count |
| Finding | Observation, interpretation, assumption sections | Each claim traceable to a frame |

Illustrative field row, using documentation addresses: `1764234000.12,192.0.2.10,198.51.100.20,HTTP`. This row is a format example only. It is labelled `NOT_TESTED` and must not be reported as a captured observation.

## Technical Explanation

A PCAP file begins with a global header that records the file format, version, timezone correction, snap length, and link type. Each frame then has a header with a timestamp, a captured length, and an original length, followed by the frame bytes. Wireshark reads the global header to learn the link type, then applies a frame dissector and a series of protocol dissectors. Each dissector converts bytes into named fields.

Display filters evaluate those fields. They do not change the file, which is why a filter can be applied and removed repeatedly. Capture filters, by contrast, act at acquisition time. A packet excluded by a capture filter is gone forever. In this lab the capture used no capture filter and a full snap length, so the analysis is based on complete laboratory packets.

TCP stream reconstruction orders segments by sequence number. Follow TCP Stream in Wireshark joins the segments of one conversation into a readable exchange. It relies on the capture containing the handshake and all subsequent segments. If the capture starts mid-stream, reconstruction may be incomplete.

## Evidence Interpretation

Separate the three layers explicitly in your finding. An observation is a decoded fact, such as a frame with source `192.0.2.10` and destination `198.51.100.20` carrying an HTTP request. An interpretation is a statement about meaning, such as "the client requested a page from the server". An assumption is an unsupported claim, such as "a specific person made the request". Only the first two belong in a careful report, and the second must be marked as an inference.

Supported conclusions from this lab are limited. You can say that certain addresses exchanged certain frames at recorded times within the capture window. You can say that the frames decoded as HTTP carried a request for a named path. You cannot say who acted, what happened before or after the window, or whether any similar traffic occurred on other segments.

## Alternative Explanations

For the observed HTTP requests, alternatives include a user clicking a link, a scripted client, a browser pre-fetch, or a health check. The packets alone may not distinguish them. For a gap between requests, alternatives include client think time, server delay, or a packet drop during acquisition. For a DNS lookup, alternatives include an application resolving a name, an operating system cache refresh, or a background service.

A careful finding lists the alternatives that fit the evidence and identifies what extra source would separate them. In this lab the extra source is your own generation script, which tells you what you caused. In a real case it might be a process list, an application log, or a configuration record. Never present one explanation as proven when others remain consistent with the same packets.

## Validation Procedure

1. Confirm the working copy hash equals the original hash.
2. Confirm the frame count in Wireshark is nonzero and matches the packet count reported by tcpdump within rounding.
3. Confirm that the `dns` filter selects at least as many frames as the number of lookups you generated.
4. Confirm that the `http` filter selects the requests you generated.
5. Confirm the TShark CSV row count is close to the frame count.
6. Confirm that every derived file has a hash recorded in the evidence log.
7. Ask a partner to repeat one filter from your written steps and compare the result.
8. Confirm that the original file is still read-only and unmodified.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The capture is synthetic and small. It does not model a busy network, packet loss, or long time ranges. The clock is the capture host clock, so absolute times may drift from another host. The link type is a virtual bridge, not a physical tapped segment. No encrypted traffic is present, so the lab does not exercise metadata analysis of TLS (Transport Layer Security). The generation script is known to you, which removes the uncertainty that a real investigation would contain. None of these limitations makes the lab worthless; they define the boundary of what it demonstrates.


## Troubleshooting

If the capture is empty, check the capture filter and interface. Packet truncation limits reconstruction; record the snap length. Encrypted payloads cannot be read; use metadata and endpoint logs instead.

## Cleanup Instructions

Stop the HTTP server and any client scripts. Keep the original capture and its hash record in the evidence store. Keep derived files in the derived directory with their hashes. Do not delete the evidence log. If the lab is a teaching exercise with no future need, you may archive the case directory and remove the virtual machines after recording that disposal in the log. Do not copy lab traffic onto a production network.

## Review Questions

1. Why must the original capture be set read-only before analysis begins?
2. What does a matching hash establish, and what does it not establish?
3. What is the difference between a capture filter and a display filter?
4. Why is the snap length set to full packets in an evidence capture?
5. Give one observation, one interpretation, and one assumption from your capture.
6. Why can the capture not prove who generated a request?
7. What would you check if the DNS filter returned no frames?
8. Name two alternative explanations for a gap between HTTP requests.
9. Why must derived files be hashed and logged?
10. How would you adapt this workflow to a capture of encrypted web traffic?

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project. Accessed 2026-11-27.
- [Wireshark PCAP file format](https://wiki.wireshark.org/Development/LibpcapFileFormat) — Wireshark community. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
