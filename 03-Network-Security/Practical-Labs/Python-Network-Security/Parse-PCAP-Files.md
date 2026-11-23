---
title: "Lab: Parse PCAP Files with Scapy"
aliases:
  - PCAP Parser Lab
  - Parse PCAP with Scapy
tags:
  - network-security
  - python
  - lab
  - pcap
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Parse PCAP Files with Scapy

> [!info]+ Key idea
>
> A PCAP file is a recorded history of packets. With Scapy you can open that file, walk packet by packet, and build summaries — protocol counts, conversations, suspicious patterns — without touching the live network. This lab parses a capture made in your own lab.

> [!warning]+ Work only with your own captures
>
> Parse only a capture you made yourself in the isolated `192.168.56.0/24` lab, or a prepared course capture. Never upload captures to public services, never parse captures containing third-party traffic, and never use the results to target anyone. Parsing is offline and passive; keep it that way.

## Title

Parse PCAP Files with Scapy: Protocol Counts, Conversations, and Layer Inspection

## Objective

You will create a small capture in your own lab (or use a prepared one), then write a complete Python program using Scapy to read the PCAP file, count protocols, list TCP conversations, and inspect header fields such as IP addresses, ports, and TCP flags. You will explain each parsing step and show how the same technique supports incident analysis.

## Difficulty

Intermediate. You need Python basics and familiarity with packet structure; see `[[IP]]`, `[[TCP]]`, `[[UDP]]`, and `[[ARP]]` in `01-Networking-Fundamentals/`, and [[Packet-Capture]] in this domain.

## Learning Outcomes

After completing this lab you will be able to:

- Read a PCAP file offline with Scapy's `rdpcap()`.
- Inspect protocol layers with `haslayer()` and layer field access.
- Count protocols and identify the busiest talkers in a capture.
- Extract TCP conversations (src IP:port → dst IP:port) and flag states.
- Use standard-library `logging` and `collections.Counter` in a real parser.
- Explain how offline packet parsing fits into a defensive investigation.

## Prerequisites

- Python 3.11+ with a venv and Scapy installed (as in [[Build-Network-Inventory-Script]]).
- A PCAP file from your own lab, for example `lab-traffic.pcap` containing ARP, DNS, TCP, and ICMP traffic between 192.168.56.10 and 192.168.56.20.
- Basic understanding of the OSI layers and packet headers.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 + Scapy | Parse packets | 3.11 / Scapy 2.5 |
| `tcpdump` | Create a small lab capture | 4.99x |
| Wireshark | Optional visual cross-check | 4.x |
| `collections`, `logging` | Standard-library helpers | bundled |

## Lab Environment

- Scanner VM 192.168.56.10 and target VM 192.168.56.20, both yours, on a host-only network.
- A capture file generated on the scanner with `tcpdump`, containing only your two hosts' traffic.
- No production or public traffic is captured. If you cannot generate one, use a prepared course capture and confirm its scope.

## Network Topology

```mermaid
flowchart LR
    SC["Your VM 192.168.56.10<br/>tcpdump capture"]
    TG["Your VM 192.168.56.20<br/>SSH / web / ping"]
    FILE["lab-traffic.pcap<br/>local file"]
    PY["Python + Scapy parser"]
    SC <-->|"lab traffic"| TG
    SC -->|"writes"| FILE
    FILE -->|"rdpcap (offline)"| PY
```

The diagram separates capture from parsing: `tcpdump` records your lab traffic to a file; Python later reads that file. The parser never opens a live socket, so it cannot send anything.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Scanner/capture VM | enp0s8 | 192.168.56.10 | Creates and parses the capture |
| Target VM | host-only | 192.168.56.20 | Generates traffic you own |
| DNS server (lab) | gateway | 192.168.56.1 | Optional, for DNS packets |
| Capture scope | — | lab-traffic.pcap | Filtered to `host 192.168.56.20` |

Only private lab addresses. The capture filter ensures no unrelated traffic is recorded.

## Safety Requirements

> [!warning]+ Passive analysis and data handling
>
> Parsing a file transmits nothing, so it is inherently safe. The risks are scope and privacy: never parse captures from networks you do not own, and do not share files that may contain identifying addresses. Keep all data local to the lab.

- If you generate the capture, filter it to your own lab host so third-party traffic is not recorded.
- Do not run the parser against live interfaces with `sniff()` in this lab; that belongs in [[Build-Network-Monitoring-Script]].
- Use the dummy credentials `labuser` / `Lab-Only-Password-123` if a login is needed for lab services.
- Set the correct regulatory domain if any wireless capture is involved (not required for wired lab capture).
- Handle captures as sensitive data; delete them in Cleanup when no longer needed.

## Initial Configuration

1. Prepare the venv and install Scapy:

```bash
mkdir -p ~/netsec-python/pcap-parse && cd ~/netsec-python/pcap-parse
python3 -m venv venv && source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install scapy
```

Expected output: `Successfully installed scapy-2.5.0`. Verification: `python -c "import scapy; print(scapy.__version__)"`.

2. Generate a small lab capture containing several protocol types:

```bash
sudo tcpdump -i enp0s8 -c 60 -nn 'host 192.168.56.20' -w lab-traffic.pcap
```

While this runs (in one terminal), generate traffic from the scanner in another terminal:

```bash
ping -c 5 192.168.56.20
curl -sS http://192.168.56.20 -o /dev/null || true
```

Purpose: create ARP, ICMP, and TCP traffic to your own target. Flags: `-c 60` limits the capture; `'host 192.168.56.20'` filters to your target; `-nn` avoids DNS lookups. Expected output: tcpdump counts 60 packets. Verification: `tcpdump -r lab-traffic.pcap -c 2 -nn` shows a few packets.

## Step-by-Step Procedure

1. Write the parser `parse_pcap.py`:

```python
#!/usr/bin/env python3
"""Offline PCAP summary with Scapy: protocol counts and TCP conversations.

Usage: python parse_pcap.py lab-traffic.pcap
This reads a file only; it never sends packets.
"""
import logging
from collections import Counter
from scapy.all import ARP, ICMP, IP, IPv6, TCP, UDP, rdpcap

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

def protocol_name(pkt):
    """Return a short protocol label for one packet."""
    if pkt.haslayer(ARP):
        return "ARP"
    if pkt.haslayer(TCP):
        return "TCP"
    if pkt.haslayer(UDP):
        return "UDP"
    if pkt.haslayer(ICMP):
        return "ICMP"
    if pkt.haslayer(IPv6):
        return "IPv6"
    if pkt.haslayer(IP):
        return "IP-other"
    return "other"

def main(path):
    logging.info("Reading capture: %s", path)
    packets = rdpcap(path)                      # load all packets from file
    logging.info("Loaded %d packet(s)", len(packets))
    counts = Counter()
    conversations = Counter()
    for pkt in packets:
        counts[protocol_name(pkt)] += 1
        if pkt.haslayer(IP) and pkt.haslayer(TCP):
            src = f"{pkt[IP].src}:{pkt[TCP].sport}"
            dst = f"{pkt[IP].dst}:{pkt[TCP].dport}"
            conversations[f"{src} -> {dst}"] += 1
    print("Protocol counts:")
    for name, n in counts.most_common():
        print(f"  {name:<10} {n}")
    print("\nTop TCP conversations:")
    for conv, n in conversations.most_common(5):
        print(f"  {conv:<40} {n} pkt")

if __name__ == "__main__":
    import sys
    if len(sys.argv) != 2:
        logging.error("usage: python parse_pcap.py <file.pcap>")
    else:
        main(sys.argv[1])
```

Line-by-line explanation of the important parts:

- `from scapy.all import ... rdpcap` imports Scapy's layer classes and `rdpcap()`, the function that reads a PCAP file into a packet list.
- `from collections import Counter` brings in a standard-library counting tool; `Counter` tallies how often each protocol or conversation appears.
- `protocol_name(pkt)` uses `pkt.haslayer()` to test, in order, whether the packet is ARP, TCP, UDP, ICMP, IPv6, or generic IP. The order matters because a TCP packet also has an IP layer, so we check TCP before IP.
- `packets = rdpcap(path)` loads the entire file into memory. For very large captures you would use `PcapReader` for streaming; fine for a lab capture.
- The main loop calls `protocol_name()` on every packet and increments the `Counter`.
- For packets that are IP and TCP, `pkt[IP].src` and `pkt[TCP].sport` give source address and port; the f-string builds a `src:port -> dst:port` label and counts it in `conversations`.
- `counts.most_common()` and `conversations.most_common(5)` return sorted (item, count) pairs for tidy reporting.
- `logging.info` records progress using the required standard-library logging; `sys.argv` validation gives a clear usage error.

2. Run the parser:

```bash
python parse_pcap.py lab-traffic.pcap
```

Expected illustrative output:

```text
INFO: Reading capture: lab-traffic.pcap
INFO: Loaded 60 packet(s)
Protocol counts:
  TCP        34
  ARP        10
  ICMP       10
  UDP         6
Top TCP conversations:
  192.168.56.10:45678 -> 192.168.56.20:80     28 pkt
  192.168.56.10:45680 -> 192.168.56.20:22      6 pkt
```

Your values will differ based on the traffic you generated.

3. Extend the script (optional) to flag TCP SYN packets without a later SYN-ACK — a simple port-scan indicator — by checking `pkt[TCP].flags & 0x02` (SYN bit) and tracking per-source SYN counts with another `Counter`. This links the parser to [[Port-Scanning]] detection.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `tcpdump -i enp0s8 -c 60 'host 192.168.56.20' -w file.pcap` | Create own lab capture | `-i`, `-c`, filter, `-w` | root | listening/count | wrong interface |
| `ping -c 5 192.168.56.20` | Generate ICMP/ARP | `-c` count | none | five replies | target down |
| `python parse_pcap.py lab-traffic.pcap` | Parse capture | file arg | none (venv) | INFO + tables | file missing |
| `tcpdump -r file.pcap -nn` | Cross-check capture | `-r`, `-nn` | none | packet lines | truncated file |

## Scripts

The complete `parse_pcap.py` is in Step 1. It depends on Scapy (installed in a venv) and the Python standard library (`logging`, `collections`, `sys`). It reads only a local file. A production version would stream large captures with `scapy.utils.PcapReader`, add time-window analysis, and feed results into a SIEM; the lab keeps it small and readable. See [[Packet-Capture]] and [[Network-Log-Analysis]] for the wider context.

## Expected Output

| Output section | Example | Interpretation |
|---|---|---|
| Protocol counts | TCP 34, ARP 10, ICMP 10, UDP 6 | Mix of your lab's traffic |
| Top conversation | 192.168.56.10 → 192.168.56.20:80 | Your HTTP test generated the most packets |
| INFO lines | Loaded 60 packet(s) | Confirms file was read |

The deliverable is a protocol breakdown and conversation list. The key learning point: packet parsing turns raw bytes into answers — who talked to whom, using which protocol, and how much. Those answers are the raw material of network forensics; see [[Network-Monitoring]] and [[Suspicious-Traffic-Detection]].

## Packet-Level Explanation

Fields the parser inspects:

| Layer | Field | Used for |
|---|---|---|
| Ethernet | dst/src MAC | Link-layer identity (not shown in basic report) |
| ARP | opcode | Distinguishes request (1) from reply (2) |
| IP | src/dst, protocol | Endpoints and which transport follows |
| TCP | sport/dport, flags | Conversations and state (SYN, ACK, RST) |
| UDP | sport/dport | DNS, DHCP-style conversations |
| ICMP | type/code | Ping request (8/0) and reply (0/0) |

Normal behaviour in your capture: ARP resolution, an ICMP ping exchange, and a TCP handshake plus data to port 80 or 22. Abnormal behaviour: a single source sending many SYNs to many ports (scanning), or ARP replies from unexpected MACs (spoofing). Defenders detect these by aggregating packet fields over time; the parser is the first step. Attackers evade by slowing down or spreading sources. All traffic here is between your own lab hosts.

## Security Analysis

Offline PCAP parsing is central to incident response: it preserves evidence and lets you re-examine it without touching the network. Compared with live monitoring, parsing is repeatable and safe, but it is only as good as the capture — if the capture missed a VLAN or direction, the analysis is blind. Captures also contain sensitive data (IPs, MACs, sometimes payloads), so handle and delete them responsibly. The parser above is defensive by design: it only reads. Extending it to detection (SYN floods, scan patterns) should stay within your lab and follow the detection-engineering practices in [[Detection-Engineering]].

## Verification

- [ ] The capture contains only traffic involving your own 192.168.56.20 host.
- [ ] Scapy is installed in the venv and imports successfully.
- [ ] The parser ran offline and did not open a live socket.
- [ ] Protocol counts include ARP, ICMP, and TCP from your generated traffic.
- [ ] The top TCP conversation matches your curl/SSH activity.
- [ ] No third-party addresses appear in the report.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: scapy` | venv not active | `source venv/bin/activate` |
| `Scapy_Exception: ... pcap` | Corrupt/truncated file | Regenerate capture with tcpdump |
| Empty conversation list | No TCP traffic generated | Run curl or SSH during capture |
| Many unexpected protocols | Capture not filtered | Recreate with `'host 192.168.56.20'` |
| Permission denied on tcpdump | Not root | Use `sudo tcpdump` |

## Cleanup

1. Deactivate the venv: `deactivate`.
2. Delete `lab-traffic.pcap` if it is no longer needed, since captures contain potentially sensitive data. Keep `parse_pcap.py`.
3. Power down lab VMs or leave them snapshotted. No configuration changes were made, so no rollback is required.
4. Confirm no packet-capture process remains: `pgrep -af tcpdump` should print nothing.

## Questions

1. Why does `protocol_name()` check TCP before IP?
2. What is the difference between `rdpcap()` and live `sniff()`, and why is `rdpcap()` safer for this lab?
3. How would you extend the parser to detect a host sending an unusually high number of SYN packets?
4. Why must you still be careful with a capture even though parsing is passive?
5. Name two limitations of analysing a single short capture window.

## References

- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Python collections.Counter documentation](https://docs.python.org/3/library/collections.html#collections.Counter) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [tcpdump(1) manual page](https://man7.org/linux/man-pages/man1/tcpdump.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
