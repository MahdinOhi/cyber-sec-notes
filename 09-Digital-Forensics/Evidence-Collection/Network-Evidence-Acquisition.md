---
title: Network Evidence Acquisition
aliases:
  - Acquiring Network Evidence
  - Network Evidence Collection
tags:
  - digital-forensics
  - evidence-collection
  - network-forensics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Network Evidence Acquisition

Network evidence acquisition is the process of identifying, capturing, and preserving data that exists on network links, network devices, and the network stacks of host systems. This note explains where network evidence lives, how it is captured without changing it, and how an examiner records what was collected.

> [!info]+ Key idea
>
> Network evidence is fast-moving and easy to lose. Capture it early, capture it at the right point, and record the capture settings so another examiner can reproduce and verify the result.

Network evidence differs from evidence on a disk. A disk holds data at rest. Network data is often in motion, held briefly in buffers, or recorded in logs that rotate. An examiner must decide what to capture before the data disappears. The same integrity rules apply as in [[Digital-Evidence]]: preserve the original, analyze a verified copy, and document every step.

```mermaid
flowchart TD
  ID["Identify network source"] --> PT["Choose capture point"]
  PT --> CAP["Capture with documented settings"]
  CAP --> HASH["Hash and store capture"]
  HASH --> COPY["Analyze a working copy"]
```

The workflow starts with source identification and ends with analysis on a copy. Every step must be recorded so another examiner can reproduce or challenge the capture.

---

## Fundamentals

### What counts as network evidence

Network evidence includes any data that describes communication between systems. Common forms are:

- Full packet captures (a recording of every frame observed on a link, often called PCAP).
- Flow records (summaries of conversations such as source, destination, ports, byte counts, and time).
- Device logs from routers, switches, firewalls, proxies, and wireless access points.
- Name resolution records from Domain Name System (DNS) servers.
- Dynamic Host Configuration Protocol (DHCP) lease records that map addresses to devices.
- NetFlow or IP Flow Information Export (IPFIX) records from routers and switches.
- Endpoint network state such as open sockets, routing tables, and Address Resolution Protocol (ARP) caches.

Each form has a different life span. A packet on a wire exists for microseconds. A flow record may live for days. A log may be overwritten within hours. The examiner's first job is to rank these by how quickly they will vanish. That ranking is the order of volatility applied to a network. See [[Order-of-Volatility]] for the general principle.

### Why acquire network evidence at all

Network evidence answers questions that disk evidence cannot. It can show which system contacted an external address, how much data moved, whether a connection was encrypted, and when a session started. It often provides the only record of activity that never touched a disk, such as a connection to a command-and-control server. It also helps correlate endpoint findings with external events. [[Network-Session-Reconstruction]] in the network forensics domain explains how captured packets become sessions.

### Capture points

The location of the capture determines what the examiner sees. The main capture points are:

- Endpoint capture. Software on a single host records traffic entering and leaving that host. It gives full detail for that host but misses traffic between other systems.
- Switched-port capture. A Switched Port Analyzer (SPAN) port or mirror port copies traffic from one or more switch ports to an observation port. It sees traffic passing through the switch.
- Network tap. A physical tap is inserted into a cable and copies the signal. It sees every frame on that link, including errors, and does not depend on switch configuration.
- Infrastructure logs. Firewalls, proxies, and routers record metadata about traffic they handle. These logs are easier to keep long term but contain less detail.

A note on terminology: a "span" in this context is a switch feature, not a length of time. A "tap" is a hardware or virtual device that duplicates traffic.

### Authorization and scope

Network capture can collect data about many people, including those not under investigation. The examiner must work within a written authorization that names the systems, links, time window, and data types in scope. Capture only what the authorization allows. If a case concerns one host, an endpoint capture is usually narrower than a switch-wide SPAN. Log every filter used, because a filter defines the boundary of what was collected.

---

## Technical internals

### How a capture is built

A capture tool uses the operating system's packet capture interface. On Linux and BSD systems this is typically `libpcap`; on Windows it is often `WinPcap` or its successor `NPcap`. The library puts the network interface into a mode where it receives a copy of every frame. The tool then writes those frames to a file with a header that records the link type and time.

Key capture settings that must be recorded:

- Interface name and link type (for example Ethernet).
- Snap length (the maximum number of bytes saved from each frame). A short snap length may cut off payloads.
- Promiscuous mode (whether the interface accepts frames not addressed to it).
- Capture filter (a BPF expression that selects which frames are saved).
- Timestamp source and resolution.
- Timezone and clock synchronization state.

A capture file is a container. Its integrity can be protected with a cryptographic hash, just like a disk image. The hash covers the file as captured. See [[Forensic-Acquisition-Verification]] and [[Cryptographic-Hashing]].

### PCAP and PCAPNG structure

The classic PCAP format starts with a global header followed by a series of packet records. Each record holds a timestamp, the captured length, the original length, and the frame bytes. PCAPNG is a newer format that supports multiple interfaces, comments, and enhanced packet blocks. [[PCAP-and-PCAPNG]] in the network forensics domain covers the formats in detail. For acquisition, the important point is that the format stores metadata about the capture itself. Preserve that metadata with the file; do not strip it during export.

### Clock synchronization

Packet timestamps come from the capturing host's clock. If that clock is wrong, the timeline is wrong. Network Time Protocol (NTP) or Precision Time Protocol (PTP) should synchronize capture hosts before collection. The examiner records the offset and the time source. [[Clock-Synchronization]] and [[Timezones]] in the log analysis domain explain how to handle offsets and zones. Never present a packet timestamp as the exact time a person acted. State the source of the timestamp and its uncertainty.

### Traffic visibility limits

Modern networks limit what a capture point can see:

- Switches forward frames only to the destination port, so a non-mirror port sees little relevant traffic.
- Virtual LANs (VLANs) isolate traffic; a capture on one VLAN misses others.
- Encryption such as Transport Layer Security (TLS) hides payload content. Metadata such as addresses, ports, and timing remains visible. See [[Encrypted-Traffic-Analysis]] in the network forensics domain.
- Wireless capture depends on the channel and the adapter's monitor mode.
- SPAN ports may drop frames under load. A tap is more reliable when completeness matters.

---

## Forensic analysis

### Observable evidence

When examining an acquired capture, the examiner observes frames, headers, and payloads. Observable facts include source and destination addresses, protocol types, ports, sequence numbers, frame lengths, and timestamps. These are facts about the file. They do not by themselves explain who caused the traffic.

### Artifacts and where they come from

Network artifacts arise from protocol behavior:

- A TCP three-way handshake indicates a connection attempt. A SYN without a reply indicates an unanswered attempt.
- DNS query and response pairs show name resolution requests.
- Repeated small packets to one external address may indicate keep-alive traffic.
- A large upload followed by a TLS session may indicate data transfer, but the content may be hidden.

[[TCP-Analysis]], [[DNS-Analysis]], and [[UDP-Analysis]] in the network forensics domain describe these artifacts in detail. This note stays focused on acquiring the data, not interpreting every protocol.

### Supported and unsupported conclusions

From a capture the examiner can support statements such as "frames with these addresses were observed on this link in this window." The examiner cannot support "this person sent those frames" without additional evidence such as authentication logs or endpoint artifacts. Addresses can be spoofed, Network Address Translation (NAT) can hide internal hosts, and a capture point can be bypassed. [[Network-Forensic-Limitations]] in the network forensics domain lists these constraints.

### Alternative explanations

Every network observation has alternatives. A flood of connections may be a misconfigured application or an attack. An unusual destination may be a new legitimate service. A missing session may mean the capture filter excluded it, the SPAN port dropped it, or the traffic used a different path. The examiner must state these alternatives and mark uncertainty explicitly.

### Reliability and correlation

A capture is reliable when its clock is synchronized, its snap length is sufficient, its filter is documented, and its hash is verified. Correlation with other sources strengthens conclusions. Match packets to firewall logs, endpoint process listings, and timezones. [[Event-Correlation]] in the log analysis domain describes correlation methods.

---

## Practical implementation

The commands below are illustrative and were not executed in this environment. Validation status: `NOT_TESTED`. Record the tool name and version used in a real case.

### Capturing with tcpdump

```bash
# Capture traffic on a chosen interface into a PCAP file.
sudo tcpdump -i eth0 -s 0 -w /work/capture/eth0-20261127.pcap \
  'not port 22' -nn
```

Purpose: `tcpdump` records frames to a file. Installation on Debian-based systems: `sudo apt install tcpdump`. Syntax and options:

- `-i eth0` selects the interface.
- `-s 0` saves the full frame (no snap-length truncation).
- `-w` writes to a file rather than the screen.
- `-nn` disables name resolution so addresses appear as numbers.
- The quoted expression is a capture filter; here it excludes Secure Shell (SSH) traffic on port 22 to avoid capturing the examiner's own management session.

Privileges: `sudo` is needed to put the interface into capture mode. Expected output: `tcpdump` prints a line stating how many packets were captured, filtered, and dropped by the kernel. Interpretation: any dropped count reduces completeness and must be recorded. Common errors: "no such device" means the interface name is wrong; "permission denied" means privileges are missing. Limitation: a filter permanently excludes data; choose it carefully and document it. Forensic relevance: keep the filter narrow but justified, and never capture to the evidence disk itself.

### Reading capture metadata with capinfos

```bash
# Show file metadata such as link type, packet count, and time range.
capinfos /work/capture/eth0-20261127.pcap
```

Purpose: `capinfos` (part of the Wireshark suite) reports capture file metadata. Installation: `sudo apt install wireshark-common` or the Wireshark package. Expected output: a text report listing file type, number of packets, first and last packet times, snap length, and link type. Interpretation: check that the snap length is zero or large enough and that the time range matches the incident window. Errors: an unreadable file indicates corruption or a wrong path. Limitation: `capinfos` reads the file; it does not verify that the capture was complete.

### Hashing and verifying a capture

```bash
# Produce a SHA-256 hash of the capture and save it as evidence metadata.
sha256sum /work/capture/eth0-20261127.pcap | tee /work/capture/eth0-20261127.pcap.sha256

# Verify later against the saved hash.
sha256sum -c /work/capture/eth0-20261127.pcap.sha256
```

Purpose: create and check a cryptographic hash. Installation: `sha256sum` is part of GNU coreutils on most Linux systems. Expected output: a hexadecimal hash on the first run and `OK` on verification. Interpretation: `OK` means the file has not changed since the hash was recorded. Errors: `FAILED` means the file differs; stop and investigate. Limitation: a hash proves the file did not change after hashing, not that the capture was correct at the time. See [[Hash-Verification]].

### Recording a collection record

A minimal collection record in YAML form can be kept beside the capture:

```yaml
evidence_id: NET-20261127-001
source: "switch SPAN port, building A, VLAN 10"
collector: "J. Doe"
start_utc: "2026-11-27T09:00:00Z"
end_utc: "2026-11-27T09:30:00Z"
timezone: "UTC"
capture_tool: "tcpdump 4.99.3"
interface: "eth0"
snap_length: 0
filter: "not port 22"
hash_algorithm: "SHA-256"
hash_value: "illustrative-placeholder"
verification: "not yet performed"
storage: "/evidence/NET-20261127-001/"
```

Purpose: preserve the context needed to interpret the file. The hash value above is a placeholder, not a real result; never fabricate hashes. Interpretation: a second examiner can reproduce the capture settings or explain why they cannot.

---

## Advanced

### Automating capture collection

Large investigations collect many captures from many sites. Automation helps, but the script must still record metadata. A Python script can wrap the capture command, compute a hash, and write a manifest.

```python
"""
Objective: capture metadata and hash a PCAP file after collection.
Dependencies: Python 3.11+ standard library only.
Installation: no third-party package required.
Validation status: NOT_TESTED. Illustrative example, not executed here.
"""
import hashlib
import subprocess
from datetime import datetime, timezone
from pathlib import Path

CAPTURE_DIR = Path("/work/capture")

def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

pcap = CAPTURE_DIR / "eth0-20261127.pcap"
if pcap.exists():
    value = sha256_file(pcap)
    record = {
        "evidence_id": "NET-20261127-001",
        "file": pcap.name,
        "size_bytes": pcap.stat().st_size,
        "utc": datetime.now(timezone.utc).isoformat(),
        "hash_algorithm": "SHA-256",
        "hash_value": value,
    }
    manifest = CAPTURE_DIR / "manifest.json"
    manifest.write_text(str(record), encoding="utf-8")
    print(f"Recorded {pcap.name} with SHA-256 {value}")
else:
    print("Capture file not found; nothing recorded")
```

Structure: `sha256_file` streams the file in one-megabyte chunks so memory use stays low. The main block writes a manifest only if the file exists. Key functions: `hashlib.sha256` computes the hash; `Path.write_text` stores the record. Execution: run after the capture completes. Expected output: a line naming the file and its hash. Error handling: a missing file produces a clear message rather than a traceback. Evidence-integrity implications: the manifest must be stored separately from the capture and itself hashed if it will be relied upon. Limitation: this records a hash, not proof that the capture was complete.

### Cross-source correlation

Network evidence becomes most powerful when combined with other sources. Align packet times with [[Windows-Event-Logs]], [[Linux-System-Logs]], and firewall logs. Normalize all times to Coordinated Universal Time (UTC) and record each source's timezone. Build a timeline as described in [[Timeline-Reconstruction-Logs]]. A connection seen in a capture should match a process or socket on the endpoint at the same instant. When it does not, investigate clock drift or a missing capture segment.

### Encrypted and tunnelled evidence

When traffic is encrypted, acquisition still works but payload analysis does not. Record that TLS or another protection was in use and that only metadata is available. Tunneling protocols can hide the true destination; see [[DNS-Tunneling-Indicators]]. Collect DNS logs and flow records alongside the packet capture so metadata survives even if payloads are unreadable.

### Anti-forensic indicators

An adversary may disable logging, clear ARP caches, or fragment packets to evade capture. Sudden gaps in flow records, a capture host that reports interface errors, or a device whose clock changed are indicators. Do not assume a gap means no activity. Record the gap as an uncertainty and seek a second source.

### Large-scale processing

At enterprise scale, full packet capture produces large files. Store captures on dedicated volumes with integrity protection. Use flow records for long retention and full capture for short windows. Index captures by time and interface. Preserve originals; run analysis on copies. See [[Evidence-Preservation-Strategy]].

---

## Summary

Network evidence acquisition requires early action, the right capture point, synchronized clocks, documented filters, and verified files. Preserve the original capture, analyze copies, and separate what the frames show from what they only suggest.

## Capture Planning and Operational Pitfalls

A good capture starts before the tool runs. The examiner plans the window, the point, and the settings, then records them. This section gives practical detail that the earlier overview leaves out.

### Defining the capture window

The capture window is the period during which frames are saved. Choose it from the incident timeline, not from convenience. If the alert occurred at 09:15 UTC, a window from 09:00 to 09:30 UTC gives context before and after the event. A window that starts after the alert will miss the beginning of the session. A window that is too long creates large files and may exceed storage. Record the exact start and end times in UTC and the timezone of the capture host.

A filter narrows the window further. A filter based on an Internet Protocol (IP) address excludes traffic to other addresses. If later evidence shows a second address was involved, the capture cannot answer that question. When the scope is narrow, state that other traffic was not collected. Do not describe a filtered capture as a complete record of the link.

### Completeness and drop counts

A capture tool reports how many packets it captured and how many the kernel dropped. A drop means a frame arrived at the host but was not saved. Drops happen when traffic arrives faster than the tool can write it, or when the buffer is too small. A capture with drops is incomplete. Record the count and the tool's reported reason. If the incident depends on a packet that may have been dropped, the capture cannot support a strong conclusion.

To reduce drops, use a fast storage device, a suitable buffer size, and a narrow filter. A network tap on a dedicated capture host is more reliable than a busy switch port. If drops persist, repeat the capture under controlled conditions with synthetic traffic and compare the two counts. This is a tool validation, not evidence of the original event.

### Working with encrypted traffic

Transport Layer Security (TLS) hides payload content. The examiner still captures useful metadata: addresses, ports, packet lengths, timing, and the Transport Layer Security handshake. Record that the payload was encrypted. Do not claim that the content of a message was observed. If the investigation needs content, seek it from an endpoint where data exists before encryption. See the network forensics domain note on encrypted traffic analysis by path text.

### A worked planning example

Assume a lab scenario where a host at 192.168.56.10 is suspected of contacting an external address. The examiner chooses an endpoint capture on that host rather than a switch-wide mirror, because the scope names one system. The window is 09:00 to 09:30 UTC. The snap length is zero. The filter includes all traffic to or from that host, with no port restriction. The capture host clock is synchronized before collection. The examiner records the interface name, tool version, filter, timezone, and start time. After capture, `capinfos` shows the packet count and time range, and a SHA-256 hash protects the file. Analysis runs on a copy. If the hash of the copy matches, the analysis is reproducible. If the packet count is lower than expected, the examiner records that uncertainty instead of assuming the host was quiet.

### Review points

Before closing a network collection, confirm that the capture point matched the scope, the filter was recorded, the snap length preserved payloads, the clock was synchronized, the file was hashed, and analysis used a copy. A missing item does not invalidate the capture, but it must be stated as a limit. See [[Evidence-Collection-Documentation]] for the record format.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Wireshark User's Guide: Capture Interfaces](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureInterfacesSection.html) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [RFC 1034: Domain Names – Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. November 1987. Accessed 2026-11-27.
- [RFC 3954: Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF. October 2004. Accessed 2026-11-27.
- [RFC 7011: IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF. September 2013. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
