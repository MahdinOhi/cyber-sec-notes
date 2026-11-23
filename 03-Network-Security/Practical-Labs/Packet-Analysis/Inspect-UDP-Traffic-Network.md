---
title: Inspecting UDP Traffic
aliases:
  - UDP Analysis Lab
  - UDP Packet Analysis
  - Inspecting Datagrams
tags:
  - network-security
  - packet-analysis
  - udp
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspecting UDP Traffic

> [!info]+ Key idea
>
> UDP (User Datagram Protocol) sends independent datagrams with a small eight-byte header and no connection setup or reliability. That simplicity makes it fast for DNS, voice, and streaming, but it also means a defender cannot rely on a handshake to tell a legitimate flow from a flood.

## Title

Inspecting UDP Datagrams and Port Behaviour on an Isolated Network

## Objective

You will generate harmless UDP traffic between your own lab VMs, capture it, and identify the four fields of the UDP header defined in RFC 768. You will compare a normal request/reply pattern with a prepared high-rate UDP capture and explain what a defender observes when a datagram flood or an unusual port appears.

## Difficulty

Beginner to Intermediate.

## Learning Outcomes

- [ ] Generate and capture UDP traffic on the isolated lab network.
- [ ] Identify source port, destination port, length, and checksum in a UDP header.
- [ ] Explain why UDP has no handshake, sequence numbers, or retransmission.
- [ ] Apply Wireshark display filters for UDP ports, length, and checksum validity.
- [ ] Recognise a high-rate UDP pattern in a prepared PCAP and describe a defensive response.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[UDP]] — the primary theory note for datagrams and port use.
- [[TCP-vs-UDP]] — the comparison that explains why UDP has no reliability.
- [[DNS]] — an example of a UDP-based application.
- The Ethernet capture lab in this directory for Wireshark navigation.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode UDP datagrams | Installed on the analysis VM |
| `tshark` | Extract UDP fields from PCAP | From the `wireshark` package |
| `nc` (netcat) | Generate a controlled UDP exchange | Ubuntu 24.04 |
| `dig` | Generate UDP DNS queries | From the `dnsutils` package |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. The server runs a UDP echo listener on port 9000, and the client sends a few short messages. A prepared capture `udp-flood.pcapng` contains a contrived high-rate UDP stream for detection practice. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Send UDP only to your own lab server and resolver. Do not flood any host, do not scan public IPs, do not intercept third-party traffic, and do not bridge the lab to production. The prepared high-rate PCAP is for offline study only; never replay it against a live system.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    C["Client VM 192.168.56.20<br/>nc UDP client"]
    S["Server VM 192.168.56.30<br/>UDP echo on port 9000"]
    R["Lab router 192.168.56.1<br/>local DNS resolver"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>udp-flood.pcapng"]
    A --- SW
    C --- SW
    S --- SW
    R --- SW
    P -.->|"offline analysis"| A
```

The analysis VM sees the client's datagrams because it is on the same isolated segment. The high-rate PCAP is a file, not live traffic.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway and local resolver | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Static address |
| Client VM | UDP datagram source | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Server VM | UDP echo service | 192.168.56.30 | 02:00:00:00:00:1E | Listens on UDP/9000 |
| UDP echo service | Lab listener | 192.168.56.30:9000 | — | Harmless echo |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` network and prepared PCAPs.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never flood a host, never intercept third-party traffic, never bridge the lab to production.
- Analyse the high-rate PCAP offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the server, start a UDP echo listener with `nc -u -l -p 9000` (install `netcat-openbsd` if missing). Confirm with `sudo ss -lunp | grep ':9000'`.
3. On the analysis VM, start Wireshark on the lab interface with capture filter `udp`.
4. Copy `udp-flood.pcapng` into `~/lab-captures/` and verify with `capinfos udp-flood.pcapng`.
5. Confirm the client can reach the server with `ping -c 2 192.168.56.30` (only to verify connectivity).

## Step-by-Step Procedure

1. On the client, send three short messages: `printf 'hello\n' | nc -u -w 1 192.168.56.30 9000`, repeated three times.
2. Stop the capture and apply the display filter `udp.port == 9000`.
3. Click one datagram and expand the User Datagram Protocol section. Record the source port, destination port, length, and checksum.
4. Confirm the Length field equals 8 bytes of header plus the payload length.
5. Generate one DNS query with `dig @192.168.56.1 www.lab.local A` and observe that DNS also uses UDP.
6. Apply `udp.checksum_bad == 1` and explain that checksum validation depends on the capture offload setting (see Troubleshooting).
7. Open `udp-flood.pcapng` and use Statistics → Packets per Second to see the rate. Compare it with your clean capture.
8. Write a short note describing the differences between the two captures.

## Commands

```bash
# Send a short UDP message to the lab echo service
printf 'hello\n' | nc -u -w 1 192.168.56.30 9000

# Confirm the UDP listener on the server
sudo ss -lunp | grep ':9000'

# Extract UDP fields from the live capture
tshark -r ~/lab-captures/udp-live.pcap -Y udp -T fields \
  -e frame.number -e udp.srcport -e udp.dstport -e udp.length -e udp.checksum

# Measure packet rate in the prepared high-rate capture
capinfos ~/lab-captures/udp-flood.pcapng
```

Purpose and syntax:

- `nc -u -w 1 <host> <port>` sends UDP datagrams; `-u` selects UDP and `-w 1` sets a one-second timeout. It needs no root.
- `ss -lunp` lists listening UDP sockets; `-l` listening, `-u` UDP, `-n` numeric, `-p` process. Root is needed to show process names.
- `tshark -Y udp` filters UDP datagrams; `-T fields -e <field>` prints the chosen fields.
- Field names: `udp.srcport` and `udp.dstport` are the two port numbers, `udp.length` is the total datagram length including the 8-byte header, and `udp.checksum` is the checksum value.
- Privileges: live capture needs root or `wireshark` group; reading a PCAP needs none.
- Expected errors: `nc: connect to 192.168.56.30 port 9000 failed` means the listener is not running; `tshark: field "udp.checksum_bad" isn't valid` indicates an older Wireshark version.
- Verification: the destination port of your messages should be 9000, and the length should equal 8 plus the message size.

```text
# Wireshark display filters for UDP analysis
udp                              # all UDP datagrams
udp.port == 9000                 # datagrams to or from the echo service
udp.dstport == 9000              # datagrams sent to the echo service
udp.length > 100                 # unusually large datagrams for this lab
udp.checksum_bad == 1            # datagrams with a bad checksum
udp.srcport == 53 || udp.dstport == 53   # DNS over UDP
```

A capture filter of `udp` records only UDP; the display filters above can be changed freely after capture. Note that a capture filter cannot test `udp.checksum_bad` because that judgement is made while decoding.

## Scripts

This Python script reads a PCAP with Scapy and reports the busiest UDP destination ports and the average datagram rate. It is read-only.

```python
#!/usr/bin/env python3
# Read-only UDP port and rate summary for a prepared capture.
from collections import Counter
from scapy.all import rdpcap, UDP, IP

ports = Counter()
times = []
for pkt in rdpcap("udp-flood.pcapng"):
    if UDP in pkt and IP in pkt:
        ports[pkt[UDP].dport] += 1
        times.append(float(pkt.time))

duration = max(times) - min(times) if times else 0
print(f"datagrams={sum(ports.values())} duration={duration:.2f}s")
if duration > 0:
    print(f"rate={sum(ports.values()) / duration:.1f} datagrams/s")
for port, n in ports.most_common(5):
    print(f"port {port}: {n} datagrams")
```

Explanation: `rdpcap` reads without network access; `pkt[UDP].dport` is the destination port; `pkt.time` provides timestamps for a rate estimate. A high datagram rate concentrated on one port is the contrived flood indicator. Run with `python3 udp_summary.py`. If the PCAP is empty of UDP, the output shows zero; verify the file with `capinfos`.

## Expected Output

A clean UDP exchange produces one datagram each way per message. Illustrative:

| No. | Time | Source | Destination | Protocol | Length | Info |
|---|---|---|---|---|---|---|
| 1 | 0.000 | 192.168.56.20 | 192.168.56.30 | UDP | 45 | 52000 → 9000 Len=7 |
| 2 | 0.001 | 192.168.56.30 | 192.168.56.20 | UDP | 45 | 9000 → 52000 Len=7 |

The Info column's `Len=7` is the payload length; the frame length of 45 includes Ethernet, IP, and the 8-byte UDP header. The prepared high-rate capture shows thousands of datagrams per second to a single port, which is abnormal for this lab.

## Packet-Level Explanation

RFC 768 defines a deliberately minimal UDP header of exactly four fields.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Source Port | 2 | Sending application's port; may be 0 if unused |
| Destination Port | 2 | Receiving application's port, e.g. 53 for DNS |
| Length | 2 | Total datagram length in bytes: 8-byte header plus payload |
| Checksum | 2 | Optional end-to-end checksum over header, payload, and a pseudo-header; zero means not computed |

There is no sequence number, acknowledgment, window, or flag field, and there is no handshake. A datagram is simply placed in an IP packet and sent. This is why UDP is called connectionless and unreliable: the application must handle loss and ordering itself if it cares. [[TCP-vs-UDP]] compares the trade-offs in detail.

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.20
    participant S as Server 192.168.56.30
    C->>S: UDP datagram src=52000 dst=9000 len=15
    S->>C: UDP datagram src=9000 dst=52000 len=15
    Note over C,S: No handshake, each datagram stands alone
```

A defender expects modest, bidirectional UDP traffic to known services: DNS to port 53, NTP to port 123, and similar application ports. Abnormal patterns include a very high rate to one port (possible UDP flood, see [[UDP-Flood]]), traffic to odd high-numbered ports that does not match an approved service, or reflection patterns where responses come from many servers to one victim. Detect with rate statistics and port distribution. Mitigate with rate limiting, firewall rules, and anti-spoofing such as ingress filtering; these defences are described but not configured in this observation lab.

## Security Analysis

UDP's lack of a handshake means an attacker can send datagrams without establishing state, which is the basis of volumetric floods and reflection attacks. For defenders, the upside is that every datagram has a source and destination port, so port distribution and rate are strong signals. The limitation is that many legitimate applications use UDP, so a high rate alone is not proof of an attack; comparing against a baseline and checking whether sources are spoofed is essential. Encryption of the payload does not hide the ports, so UDP metadata remains useful.

## Verification

1. In Wireshark, apply `udp.port == 9000` and confirm your three messages and their echoes appear.
2. Confirm each datagram's Length field equals 8 plus the payload length shown in the Info column.
3. Use `dig @192.168.56.1 www.lab.local A` and confirm a UDP datagram to destination port 53 appears.
4. Run the Python script on `udp-flood.pcapng` and confirm the rate is far higher than in your clean capture.

## Troubleshooting

- No echo received: confirm `nc -u -l -p 9000` is still running on the server and that no firewall blocks UDP/9000.
- Wireshark marks every checksum bad: many network cards offload checksum calculation, so the captured checksum can be incomplete; disable checksum offload on the lab interface or ignore the field for this lab.
- Length seems too large: remember it includes the 8-byte header; subtract 8 for the payload length.
- Capture shows DNS but not your messages: check the capture filter; `udp` should include both.
- Python reports a very low rate: confirm timestamps with `capinfos` and that the prepared file is the high-rate one.

## Cleanup

1. Stop the Wireshark capture and the `nc` listener on the server with `Ctrl+C`.
2. Remove the temporary live capture if no longer needed: `rm ~/lab-captures/udp-live.pcap`.
3. Restore all VMs to the pre-lab snapshot.
4. Confirm no capture or listener is running with `pgrep -a tshark` and `pgrep -a nc`.

## Questions

1. Why does UDP have no retransmission mechanism?
2. What does the Length field include, and how do you find the payload length?
3. Why might a captured UDP checksum appear invalid even on a healthy link?
4. How does a defender distinguish a legitimate high-rate UDP service from a flood?
5. What role does anti-spoofing play against UDP reflection attacks?

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — J. Postel, IETF, August 1980, Accessed 2026-11-23.
- [RFC 1071: Computing the Internet Checksum](https://www.rfc-editor.org/rfc/rfc1071) — R. Braden, D. Borman, C. Partridge, IETF, September 1988, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: UDP](https://www.wireshark.org/docs/dfref/u/udp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [nc(1) man page](https://man7.org/linux/man-pages/man1/nc.1.html) — Linux man-pages project, current, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
