---
title: Detecting Unusual Traffic Patterns
aliases:
  - Traffic Anomaly Lab
  - Unusual Traffic Detection Lab
  - Baseline Comparison Lab
tags:
  - network-security
  - packet-analysis
  - anomaly-detection
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Detecting Unusual Traffic Patterns

> [!info]+ Key idea
>
> Anomaly detection starts with a baseline: what normal traffic looks like on your own network. Comparing a prepared abnormal capture against that baseline using packet counts, conversations, and protocol fields reveals scanning, floods, and beaconing that a single packet would not expose.

## Title

Detecting Unusual Traffic Patterns by Comparing a Lab Baseline with an Anomalous Capture

## Objective

You will build a simple traffic baseline from a prepared normal capture, compare it with a prepared anomalous capture, and use Wireshark and `tshark` statistics to identify top talkers, unusual ports, scan-like connection patterns, and high-rate flows. You will explain what a defender sees and what the limits of the evidence are.

## Difficulty

Intermediate.

## Learning Outcomes

- [ ] Describe a traffic baseline and why it must come from your own environment.
- [ ] Use Wireshark statistics and `tshark` to summarise endpoints, conversations, and protocol hierarchy.
- [ ] Compare normal and anomalous captures and list at least three concrete differences.
- [ ] Identify the IPv4 header fields a defender uses to profile traffic.
- [ ] Explain how scanning, flooding, and beaconing appear in capture statistics.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[IP]] — the IPv4 header and addressing.
- [[TCP]], [[UDP]], [[ICMP]] — the transport and diagnostic protocols seen in the captures.
- [[Traffic-Baselines]] — the baseline concept.
- The packet analysis labs earlier in this directory for display filter practice.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Statistics, conversations, protocol hierarchy | Installed on the analysis VM |
| `tshark` | Command-line statistics from PCAPs | From the `wireshark` package |
| `capinfos` | Capture duration and totals | From the `wireshark` package |
| Python 3.11+ | Simple top-talker report | Installed on the analysis VM |

## Lab Environment

Use one analysis VM with two prepared captures: `baseline.pcapng` (ordinary lab traffic) and `anomaly.pcapng` (the same lab plus contrived scanning and high-rate behaviour). No live attack traffic is generated. This keeps the lab entirely offline and prevents any risk to a real network. Take a snapshot and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Analyse prepared PCAPs only. Never scan public IPs, never flood a host, never intercept third-party traffic, and never bridge the lab to production. The anomalous capture is evidence, not a script to replay. Any detection conclusions apply only to this synthetic lab dataset.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark + tshark"]
    B["Prepared baseline.pcapng<br/>normal lab traffic"]
    C["Prepared anomaly.pcapng<br/>contrived scan + flood"]
    D["Statistics<br/>endpoints, conversations, hierarchy"]
    E["Report<br/>differences and indicators"]
    B --> A
    C --> A
    A --> D
    D --> E
```

All evidence comes from two files read by one offline analysis VM; no packets are placed on the wire.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Offline analysis host | 192.168.56.10 | 02:00:00:00:00:0A | Reads prepared files |
| Client VM | Normal host in baseline | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Server VM | Normal service host | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Scanner (PCAP only) | Contrived scan source | 192.168.56.77 | 02:00:00:00:00:4D | Exists only in the anomalous file |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

The scanner address is illustrative data inside the prepared file, not a live host.

## Safety Requirements

- Use only prepared PCAPs on an isolated analysis VM.
- Snapshot the VM before the lab; restore during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never flood a host, never intercept third-party traffic, never bridge the lab to production, and never replay the anomalous file.
- State clearly that the anomaly is synthetic when reporting results.

## Initial Configuration

1. Start the analysis VM, create `~/lab-captures/`, and copy both prepared files into it.
2. Verify both files with `capinfos ~/lab-captures/baseline.pcapng ~/lab-captures/anomaly.pcapng` and record packet counts and durations.
3. Open Wireshark and confirm it can read each file without errors.
4. Create a working folder for your report, for example `~/lab-reports/`.
5. Confirm Python is available with `python3 --version`.

## Step-by-Step Procedure

1. Open `baseline.pcapng`. Use Statistics → Protocol Hierarchy to record the percentage of TCP, UDP, ARP, and ICMP traffic.
2. Use Statistics → Endpoints → IPv4 to list the busiest talkers and note their byte and packet counts.
3. Use Statistics → Conversations → IPv4 to list the normal conversations between the lab hosts.
4. Use Statistics → I/O Graph to see how traffic varies over time; describe the shape in one sentence.
5. Repeat steps 1 to 4 with `anomaly.pcapng`.
6. Compare the two: identify the new talker `192.168.56.77`, the large number of short conversations from it, and any sharp rate spike.
7. Apply the display filter `ip.addr == 192.168.56.77` to isolate the scanner's traffic and note the destination ports and flags.
8. Apply `tcp.flags.syn == 1 && tcp.flags.ack == 0` and check whether most SYNs come from one source.
9. Use `tshark -q -z conv,tcp` to produce a conversation list and compare it with the Wireshark view.
10. Write a short report listing at least three differences and one hypothesis, clearly labelled as a hypothesis.

## Commands

```bash
# Capture metadata: totals and duration for both files
capinfos ~/lab-captures/baseline.pcapng ~/lab-captures/anomaly.pcapng

# Protocol hierarchy for the anomalous capture
tshark -r ~/lab-captures/anomaly.pcapng -q -z io,phs

# Top IPv4 endpoints by packets
tshark -r ~/lab-captures/anomaly.pcapng -q -z endpoints,ip

# TCP conversation list
tshark -r ~/lab-captures/anomaly.pcapng -q -z conv,tcp

# Count SYN packets without SYN-ACK from the contrived scanner
tshark -r ~/lab-captures/anomaly.pcapng \
  -Y "ip.src == 192.168.56.77 && tcp.flags.syn == 1 && tcp.flags.ack == 0" | wc -l
```

Purpose and syntax:

- `capinfos` prints packet count, duration, and capture filter for each file; duration is needed to convert counts into rates.
- `tshark -q -z io,phs` prints the protocol hierarchy summary, equivalent to Wireshark's Statistics → Protocol Hierarchy.
- `-z endpoints,ip` lists IPv4 endpoints with packet and byte totals; `-z conv,tcp` lists TCP conversations with packet and byte counts in both directions.
- The final `tshark -Y` filter combines an IP address with the SYN-only condition; `wc -l` counts matching lines.
- Privileges: all commands read files and need none.
- Expected errors: `tshark: "endpoints,ip" is not a valid -z argument` means use a current Wireshark version; if a file is missing, `capinfos` reports it cannot open the file.
- Verification: the endpoint totals should sum to the packet count reported by `capinfos` (minus non-IP frames such as ARP).

```text
# Wireshark display filters for pattern detection
ip.addr == 192.168.56.77                          # all traffic to or from the scanner
tcp.flags.syn == 1 && tcp.flags.ack == 0          # connection attempts
icmp.type == 8                                    # echo requests
udp.dstport >= 1024                               # high-numbered UDP destinations
dns.flags.rcode == 3                              # NXDOMAIN responses
tcp.len == 0 && tcp.flags.ack == 1                # pure ACKs, useful for beaconing checks
```

Display filters change only what you see; the underlying capture is unchanged. This makes them safe for iterative investigation. A capture filter, by contrast, decides what is recorded and cannot be undone.

## Scripts

This Python script reads a PCAP with Scapy and prints the top five source IP addresses by packet count. It is read-only.

```python
#!/usr/bin/env python3
# Read-only top-talker report for a prepared capture.
from collections import Counter
from scapy.all import rdpcap, IP

counts = Counter()
for pkt in rdpcap("anomaly.pcapng"):
    if IP in pkt:
        counts[pkt[IP].src] += 1

for ip, n in counts.most_common(5):
    print(f"{ip:15} {n:6} packets")
```

Explanation: `rdpcap` reads the file without network access; `pkt[IP].src` is the source address; `Counter.most_common(5)` returns the five busiest sources. Run with `python3 top_talkers.py`. A source that is absent from the baseline but dominant in the anomalous file is a strong lead. The script counts packets, not bytes, so combine it with `tshark -z endpoints,ip` for a fuller picture. If Scapy cannot open pcapng, convert with `tshark -r anomaly.pcapng -w anomaly.pcap` first.

## Expected Output

Illustrative protocol hierarchy comparison:

| Protocol | Baseline share | Anomalous share | Interpretation |
|---|---|---|---|
| TCP | 70% | 92% | Contrived scan dominates the anomalous file |
| UDP | 15% | 5% | Smaller relative share, not necessarily fewer packets |
| ARP | 10% | 2% | Normal resolution still present |
| ICMP | 5% | 1% | Few diagnostic messages |

Illustrative endpoint totals:

| IP address | Baseline packets | Anomalous packets | Note |
|---|---|---|---|
| 192.168.56.20 | 420 | 430 | Normal client |
| 192.168.56.30 | 390 | 410 | Normal server |
| 192.168.56.77 | 0 | 3,100 | Contrived scan source, absent from baseline |

These numbers are illustrative; the prepared files determine the real values. The key is the qualitative difference: a new host, a large number of short conversations, and a rate spike.

## Packet-Level Explanation

All anomalous behaviour still rides inside ordinary IPv4 packets, so the IPv4 header from RFC 791 is the common field set a defender profiles first.

| Field | Size (bytes) | Relevance to anomaly detection |
|---|---|---|
| Version / IHL | 1 | IPv4 and header length; unexpected values indicate malformed traffic |
| DSCP / ECN | 1 | Marking; unusual values may indicate misconfiguration or QoS abuse |
| Total Length | 2 | Many tiny packets suggest scanning; many maximum-size packets suggest bulk transfer |
| Identification | 2 | Used in fragmentation; sequential values can fingerprint a host |
| Flags / Fragment Offset | 2 | Unexpected fragmentation can indicate evasion attempts |
| Time to Live | 1 | Often reveals the operating system or a spoofed source |
| Protocol | 1 | 6 TCP, 17 UDP, 1 ICMP; a shift in protocol mix can be significant |
| Header Checksum | 2 | Many bad checksums suggest corruption or a crafted packet generator |
| Source IP | 4 | Identifies the talker; compare against an approved list |
| Destination IP | 4 | Many distinct destinations from one source suggests scanning |
| Options | variable | Rare in normal traffic; can be used for record-route probes |

A defender expects a stable set of source addresses, a familiar protocol mix, and conversations that match known services. Scanning appears as one source contacting many destinations or ports with short, often unanswered, TCP SYNs. Flooding appears as a sharp rate spike and a large packet share for one protocol. Beaconing appears as small, regular, periodic connections to one destination; it is best seen with an I/O Graph over a long capture rather than in a short lab file.

```mermaid
flowchart TD
    A["Prepared captures"] --> B["Build baseline:<br/>endpoints, conversations, protocols"]
    B --> C["Compare anomalous capture"]
    C --> D{"Difference?"}
    D -->|new source| E["Investigate source with ip.addr filter"]
    D -->|rate spike| F["Investigate with I/O Graph"]
    D -->|port change| G["Check service inventory"]
    E --> H["Hypothesis + evidence"]
    F --> H
    G --> H
```

Each box represents a step you performed in Wireshark or `tshark`. The final hypothesis must be checked against more evidence before it is treated as a finding.

## Security Analysis

Pattern detection scales better than reading packets one by one, which is why enterprises use flow data and IDS dashboards rather than manual PCAP review. Its strength is finding behaviour that has no single malicious-looking packet. Its limitation is that statistics are ambiguous: a backup job can look like a flood, and a new legitimate service can look like scanning. Always compare against a baseline from the same environment and corroborate with asset inventories and logs. Detection engineering, covered in [[Detection-Engineering]] and [[Network-Signature-Based-Detection]], turns these observations into repeatable rules with tuned thresholds.

## Verification

1. Confirm `capinfos` reports a higher packet rate for `anomaly.pcapng` than for `baseline.pcapng` when duration is considered.
2. Confirm `tshark -q -z endpoints,ip` lists `192.168.56.77` as a top source in the anomalous file but not in the baseline.
3. Apply `ip.addr == 192.168.56.77` in Wireshark and confirm the frames are short and target many ports or hosts.
4. Run the Python script and confirm the new source appears in the top five only for the anomalous file.
5. Confirm your report labels the anomaly as synthetic and derived from a prepared PCAP.

## Troubleshooting

- Statistics omit ARP: `-z endpoints,ip` only counts IP endpoints; use `-z endpoints,eth` for MAC-level totals.
- Protocol percentages seem misleading: percentages are relative to packet counts, so a flood of one protocol shrinks the others even if their absolute counts are unchanged.
- Capture files will not open: verify with `capinfos`; convert pcapng to pcap with `tshark -w` if your tool is older.
- Scapy counts differ from Wireshark: Scapy counts packets with an IPv4 layer, whereas Wireshark endpoints include both directions; define your counting method explicitly.
- I/O Graph looks flat: use a shorter time interval or confirm the capture actually contains the rate spike.

## Cleanup

1. Close both captures in Wireshark and delete any temporary converted files: `rm ~/lab-captures/anomaly.pcap`.
2. Keep your report in `~/lab-reports/` if you need it; otherwise remove it.
3. Restore the analysis VM to the pre-lab snapshot.
4. Confirm no capture process is running with `pgrep -a tshark`.

## Questions

1. Why must a baseline come from the same environment as the capture being compared?
2. Which IPv4 header field tells you the traffic is TCP, UDP, or ICMP?
3. How does scanning appear in an endpoint or conversation summary?
4. Why can a high packet rate be ambiguous evidence of an attack?
5. What additional evidence would you seek before declaring the synthetic scanner a real incident?

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark User Guide: Statistical Summary](https://www.wireshark.org/docs/wsug_html_chunked/ChStatSummary.html) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Team, current, Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, February 2007, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
- [MITRE ATT&CK: Network Discovery](https://attack.mitre.org/tactics/TA0007/) — MITRE, current, Accessed 2026-11-23.
