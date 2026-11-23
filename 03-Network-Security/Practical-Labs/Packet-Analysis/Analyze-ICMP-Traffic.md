---
title: Analyzing ICMP Traffic
aliases:
  - ICMP Analysis Lab
  - ICMP Packet Analysis
  - Ping Analysis Lab
tags:
  - network-security
  - packet-analysis
  - icmp
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing ICMP Traffic

> [!info]+ Key idea
>
> ICMP (Internet Control Message Protocol) carries diagnostic and error messages such as echo request and reply, destination unreachable, and time exceeded. It has no TCP or UDP ports, so defenders identify it by IP protocol number 1 and by its Type and Code fields.

## Title

Analyzing ICMP Echo, Error, and Time-Exceeded Messages on an Isolated Network

## Objective

You will generate ICMP traffic with `ping` and `traceroute` between your own lab VMs, capture it, and identify the ICMP header fields defined in RFC 792. You will then inspect a prepared PCAP containing an ICMP flood pattern and explain how a defender separates normal diagnostics from abuse.

## Difficulty

Beginner to Intermediate.

## Learning Outcomes

- [ ] Generate and capture ICMP echo request and reply messages on the lab network.
- [ ] Identify the Type, Code, Checksum, Identifier, and Sequence Number fields in ICMP messages.
- [ ] Explain the meaning of common types: 0, 3, 8, and 11.
- [ ] Apply Wireshark display filters for ICMP types and codes.
- [ ] Recognise a high-rate ICMP pattern in a prepared PCAP and describe mitigation.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[ICMP]] — the primary theory note for message types and error reporting.
- [[IP]] — ICMP is carried directly inside IP with protocol number 1.
- [[OSI-Model]] — ICMP sits at the network layer alongside IP.
- The Ethernet capture lab in this directory for Wireshark basics.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode ICMP messages | Installed on the analysis VM |
| `tshark` | Extract ICMP fields from PCAP | From the `wireshark` package |
| `ping` | Generate echo request and reply | `iputils-ping` on Ubuntu 24.04 |
| `traceroute` | Generate time-exceeded messages | `traceroute` package |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. The client pings the server and runs `traceroute` to the lab router. A prepared capture `icmp-flood.pcapng` contains a contrived high-rate echo stream for detection practice. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Ping only your own lab hosts. Do not flood, do not run smurf-style attacks, never scan public IPs, never intercept third-party traffic, and never bridge the lab to production. The prepared high-rate PCAP is evidence to analyse offline; never replay it onto a live network.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    C["Client VM 192.168.56.20<br/>ping + traceroute"]
    S["Server VM 192.168.56.30<br/>ping target"]
    R["Lab router 192.168.56.1<br/>traceroute target"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>icmp-flood.pcapng"]
    A --- SW
    C --- SW
    S --- SW
    R --- SW
    P -.->|"offline analysis"| A
```

All generated ICMP stays inside the isolated segment. The prepared flood capture is a file only.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway and traceroute target | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Static address |
| Client VM | ICMP source | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Server VM | Echo target | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` network and prepared PCAPs.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never flood a host, never intercept third-party traffic, never bridge the lab to production.
- Keep `ping -c` counts small and use default intervals; do not use flood options.
- Analyse the high-rate PCAP offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the analysis VM, start Wireshark on the lab interface with capture filter `icmp`.
3. Copy `icmp-flood.pcapng` into `~/lab-captures/` and verify with `capinfos icmp-flood.pcapng`.
4. Confirm the client can reach the server with one `ping -c 2 192.168.56.30` before you start recording.
5. Note that ICMP has no port numbers, so a capture filter of `icmp` matches by IP protocol number.

## Step-by-Step Procedure

1. On the client, run `ping -c 4 192.168.56.30` while Wireshark records.
2. Stop the capture and apply the display filter `icmp`.
3. Click an echo request and record the Type, Code, Checksum, Identifier, and Sequence Number.
4. Click the matching reply and confirm Type changes to 0 while Identifier and Sequence Number stay the same.
5. On the client, run `traceroute -n 192.168.56.1` and capture the result.
6. Apply `icmp.type == 11` to find time-exceeded messages generated by traceroute.
7. To produce a destination-unreachable message, ping an unused lab address such as `192.168.56.250` from the client and filter `icmp.type == 3`.
8. Open `icmp-flood.pcapng`, apply `icmp.type == 8`, and use Statistics → Packets per Second to compare its rate with your clean capture.
9. Write a short conclusion comparing the two captures.

## Commands

```bash
# Generate four echo request/reply pairs
ping -c 4 192.168.56.30

# Generate time-exceeded messages using the lab router as the target
traceroute -n 192.168.56.1

# Trigger a destination-unreachable response from an unused lab address
ping -c 2 192.168.56.250

# Extract ICMP fields from the live capture
tshark -r ~/lab-captures/icmp-live.pcap -Y icmp -T fields \
  -e frame.number -e icmp.type -e icmp.code -e icmp.ident -e icmp.seq

# Measure the rate in the prepared flood capture
capinfos ~/lab-captures/icmp-flood.pcapng
```

Purpose and syntax:

- `ping -c 4 <host>` sends four echo requests; `-c` bounds the count so no flood occurs.
- `traceroute -n <host>` sends probes with increasing TTL values; `-n` avoids DNS lookups. Each router that drops a probe replies with an ICMP time-exceeded message.
- `tshark -Y icmp` filters ICMP; `-T fields -e <field>` prints the chosen fields.
- Field names: `icmp.type` is the message type, `icmp.code` refines it, `icmp.ident` is the identifier, and `icmp.seq` is the sequence number.
- Privileges: `ping` needs no root in most distributions (or the `ping_group_range` sysctl is configured); `traceroute` needs no root with UDP or ICMP methods; reading a PCAP needs none; capture needs root or `wireshark` group.
- Expected errors: `ping: 192.168.56.250: ... Destination Host Unreachable` is the expected result for step 7, not a fault; `traceroute: operation not permitted` means use the `-U` UDP method or run with `sudo` on the lab VM.
- Verification: request and reply must share the same Identifier and Sequence Number, with Type 8 then Type 0.

```text
# Wireshark display filters for ICMP analysis
icmp                         # all ICMP messages
icmp.type == 0               # echo reply
icmp.type == 8               # echo request
icmp.type == 3               # destination unreachable
icmp.type == 11              # time exceeded
icmp.code == 0               # code 0 within the selected type
icmp.type == 3 && icmp.code == 3   # destination unreachable, port unreachable
```

Because ICMP has no ports, the display filter uses type and code. The capture filter `icmp` selects IP protocol number 1 before storage, which keeps the capture small.

## Scripts

This Python script reads a PCAP with Scapy and counts ICMP messages by type, then estimates the echo request rate. It is read-only.

```python
#!/usr/bin/env python3
# Read-only ICMP type histogram and echo rate for a prepared capture.
from collections import Counter
from scapy.all import rdpcap, ICMP

types = Counter()
times = []
for pkt in rdpcap("icmp-flood.pcapng"):
    if ICMP in pkt:
        types[pkt[ICMP].type] += 1
        if pkt[ICMP].type == 8:
            times.append(float(pkt.time))

print("ICMP type histogram:")
for t, n in sorted(types.items()):
    print(f"  type {t}: {n}")
if len(times) > 1:
    rate = len(times) / (max(times) - min(times))
    print(f"echo request rate: {rate:.1f} per second")
```

Explanation: `rdpcap` reads the file without network access; `pkt[ICMP].type` is the ICMP type number; `Counter` builds a histogram; timestamps of type 8 messages give the echo request rate. A very high rate is the contrived flood indicator. Run with `python3 icmp_histogram.py`. If no ICMP is found, verify the file with `capinfos`.

## Expected Output

A clean ping produces eight frames: four requests and four replies. Illustrative:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000 | 192.168.56.20 | 192.168.56.30 | ICMP | Echo (ping) request id=0x1234, seq=1/256 |
| 2 | 0.001 | 192.168.56.30 | 192.168.56.20 | ICMP | Echo (ping) reply id=0x1234, seq=1/256 |

The `seq=1/256` display shows the sequence number in two byte orders; the important point is that request and reply share `id` and `seq`. The prepared flood capture shows a much higher request rate and no balanced replies.

## Packet-Level Explanation

RFC 792 defines the ICMP header. The first four bytes are common to all ICMP messages; the remaining bytes depend on the type.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Type | 1 | Message category, e.g. 0 echo reply, 3 destination unreachable, 8 echo request, 11 time exceeded |
| Code | 1 | Further detail within a type, e.g. code 0 network unreachable, code 3 port unreachable for type 3 |
| Checksum | 2 | One's complement checksum over the ICMP message |
| Rest of header | 4 | Varies by type; for echo messages it is Identifier and Sequence Number |
| Payload | variable | Echo data is copied back unchanged in the reply; error messages include the offending IP header and first 8 bytes of payload |

ICMP is carried directly in an IP packet with protocol number 1; it has no TCP or UDP port numbers. This is why the summary line in [[MEMORY]] warns against assigning ports to ICMP.

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.20
    participant S as Server 192.168.56.30
    C->>S: Echo request Type=8 Id=0x1234 Seq=1
    S->>C: Echo reply Type=0 Id=0x1234 Seq=1
    Note over C: data copied back unchanged
```

A defender expects a small, balanced number of echo requests and replies used for diagnostics, plus occasional error messages such as time exceeded from traceroute. Abnormal patterns include a very high rate of echo requests (possible ICMP flood, see [[ICMP-Flood]]), requests with a spoofed source address used for reflection (see [[Reflection-Attacks]]), or large payloads used as a covert channel. Detect with type filters and rate statistics; mitigate with rate limiting, ingress filtering to block spoofed sources, and firewall rules that block unnecessary ICMP from untrusted zones. These defences are described, not implemented, in this observation lab.

## Security Analysis

ICMP is essential for network diagnostics, so blocking it entirely causes operational problems; defenders therefore tune it rather than drop it everywhere. Its security relevance lies in the fact that error messages reveal network structure and that echo traffic can be used to exhaust bandwidth or a host's reply capacity. The limitation of ICMP analysis is that a capture on one segment cannot show the wider path, and many operating systems rate-limit ICMP replies, which can distort rate estimates. Combining PCAP evidence with router and firewall logs gives a more reliable picture.

## Verification

1. In Wireshark, apply `icmp.type == 8` and confirm four echo requests; apply `icmp.type == 0` and confirm four replies.
2. Confirm a request and its reply share the same Identifier and Sequence Number.
3. Apply `icmp.type == 11` after traceroute and confirm at least one time-exceeded message.
4. Run the Python script on the prepared PCAP and confirm its request rate is much higher than in your clean capture.

## Troubleshooting

- No replies to the unused address: the host may not generate an unreachable message; use `ping -c 2 192.168.56.250` and check `icmp.type == 3` from the router, not the server.
- `traceroute` shows only one hop: the lab has a single router, which is expected; ask it to target a second lab hop if you need more time-exceeded messages.
- Wireshark shows ICMP but no Identifier: some ICMP error messages do not have echo fields; select an echo request instead.
- Capture filter `icmp` matches nothing: confirm you selected the correct lab interface.
- Python histogram is empty: confirm the prepared file contains ICMP with `capinfos` and `tshark -Y icmp`.

## Cleanup

1. Stop the Wireshark capture and any running ping or traceroute.
2. Remove the temporary live capture if no longer needed: `rm ~/lab-captures/icmp-live.pcap`.
3. Restore all VMs to the pre-lab snapshot.
4. Confirm no capture or ping process is running with `pgrep -a tshark` and `pgrep -a ping`.

## Questions

1. Why does ICMP not have port numbers?
2. What do Type 8 and Type 0 mean, and what stays the same between them?
3. Which ICMP type and code indicate a port-unreachable error?
4. How does traceroute use time-exceeded messages?
5. Why should a defender rate-limit ICMP rather than block it completely?

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [RFC 4884: Extended ICMP to Support Multi-Part Messages](https://www.rfc-editor.org/rfc/rfc4884) — A. Atlas, IETF, April 2007, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ICMP](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [ping(8) man page](https://man7.org/linux/man-pages/man8/ping.8.html) — Linux man-pages project, current, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
