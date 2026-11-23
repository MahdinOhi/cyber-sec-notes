---
title: Inspecting the TCP Three-Way Handshake
aliases:
  - TCP Handshake Lab
  - Three-Way Handshake Analysis
  - Inspecting SYN SYN-ACK ACK
tags:
  - network-security
  - packet-analysis
  - tcp
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspecting the TCP Three-Way Handshake

> [!info]+ Key idea
>
> TCP establishes a reliable connection with a three-message exchange: SYN, SYN-ACK, and ACK. Each message carries sequence and acknowledgment numbers that a defender can read to reconstruct connections, spot half-open sessions, and recognise the early stages of a SYN flood.

## Title

Inspecting the TCP Three-Way Handshake in a Lab Capture

## Objective

You will open a TCP connection to a service on your own lab server, capture the handshake, and identify the TCP header fields and flag combinations in each of the three messages. You will compare a clean handshake with a prepared PCAP showing incomplete handshakes and explain the defensive significance.

## Difficulty

Intermediate. You should already understand [[TCP]] and the OSI model.

## Learning Outcomes

- [ ] Capture a complete TCP three-way handshake on the isolated lab network.
- [ ] Identify every TCP header field defined in RFC 793 in a captured segment.
- [ ] Explain how sequence numbers, acknowledgment numbers, and flags change across SYN, SYN-ACK, and ACK.
- [ ] Apply Wireshark display filters for each handshake stage.
- [ ] Recognise half-open connections in a prepared PCAP and describe a SYN flood indicator.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[TCP]] — the primary theory note for reliability and connection state.
- [[TCP-Three-Way-Handshake]] — the dedicated handshake note.
- [[IP]] and [[OSI-Model]] — TCP runs over IP and is wrapped in an Ethernet frame.
- The Ethernet capture lab in this directory for Wireshark basics.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode TCP segments and flags | Installed on the analysis VM |
| `tshark` | Extract TCP fields from PCAP | From the `wireshark` package |
| `nc` (netcat) or a local HTTP service | Act as the lab server | Ubuntu 24.04 |
| `curl` | Generate a clean client connection | Ubuntu 24.04 |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. The server VM runs a harmless test listener on TCP port 8000. The client connects to it with `curl`, producing a normal handshake. A prepared capture `tcp-handshake-anomaly.pcapng` shows many SYN segments without completing handshakes. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Connect only to your own lab server. Do not send traffic to public addresses, do not flood or scan any host, do not intercept third-party traffic, and do not bridge the lab to production. The anomaly PCAP is for offline study; never replay it against a live system.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    C["Client VM 192.168.56.20<br/>curl"]
    S["Server VM 192.168.56.30<br/>listener on TCP/8000"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>tcp-handshake-anomaly.pcapng"]
    A --- SW
    C --- SW
    S --- SW
    P -.->|"offline analysis"| A
```

The analysis VM is on the same segment and sees the handshake between client and server. The prepared PCAP contains contrived incomplete handshakes for detection practice only.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Static address |
| Client VM | Connection initiator | 192.168.56.20 | 02:00:00:00:00:14 | Runs `curl` |
| Server VM | Connection responder | 192.168.56.30 | 02:00:00:00:00:1E | Listens on TCP/8000 |
| Test service | Lab listener | 192.168.56.30:8000 | — | Simple local HTTP server |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` host-only network and prepared PCAPs.
- Snapshot all VMs before the lab; restore them during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never flood or send malformed traffic, never intercept third-party traffic, never bridge the lab to production.
- Do not replay the anomaly PCAP onto a live network.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the server, start a harmless listener: `python3 -m http.server 8000 --bind 192.168.56.30` in a directory containing a small test file.
3. Confirm it is listening: `sudo ss -ltnp | grep ':8000'`.
4. On the analysis VM, start Wireshark on the lab interface with capture filter `tcp port 8000`.
5. Copy `tcp-handshake-anomaly.pcapng` into `~/lab-captures/` and verify with `capinfos tcp-handshake-anomaly.pcapng`.

## Step-by-Step Procedure

1. From the client, run `curl http://192.168.56.30:8000/` to open one TCP connection and fetch a small file.
2. Stop the capture and apply the display filter `tcp.flags.syn == 1 && tcp.flags.ack == 0` to show only the initial SYN.
3. Click the SYN frame and record the source port, destination port, initial sequence number (ISN), window size, and the SYN flag.
4. Change the filter to `tcp.flags.syn == 1 && tcp.flags.ack == 1` to view the SYN-ACK. Record its sequence number and acknowledgment number, and confirm the acknowledgment is the client's ISN plus one.
5. Change the filter to `tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0` to view the pure ACK. Confirm its acknowledgment number is the server's ISN plus one.
6. Use Wireshark's Statistics → Conversations to confirm one TCP conversation between `192.168.56.20` and `192.168.56.30`.
7. Optionally right-click the SYN packet and choose Follow → TCP Stream to see the complete request and response after the handshake.
8. Open the prepared anomaly PCAP and apply the SYN-only filter. Observe many SYNs with no matching SYN-ACK or ACK.

## Commands

```bash
# Generate a clean connection from the client
curl http://192.168.56.30:8000/

# Show listening test service on the server
sudo ss -ltnp | grep ':8000'

# Extract handshake fields from the live capture
tshark -r ~/lab-captures/handshake-live.pcap \
  -Y "tcp.flags.syn == 1 || (tcp.flags.ack == 1 && tcp.len == 0)" -T fields \
  -e frame.number -e tcp.srcport -e tcp.dstport -e tcp.seq -e tcp.ack \
  -e tcp.flags -e tcp.window_size

# Count unacknowledged SYNs in the prepared anomaly capture
tshark -r ~/lab-captures/tcp-handshake-anomaly.pcapng \
  -Y "tcp.flags.syn == 1 && tcp.flags.ack == 0" | wc -l
```

Purpose and syntax:

- `curl http://192.168.56.30:8000/` opens a TCP connection to the lab server; no public address is involved.
- `ss -ltnp` lists listening TCP sockets; `-l` listening, `-t` TCP, `-n` numeric, `-p` process. It requires root only to see process names.
- `tshark -Y` applies a display filter; the expression above matches any SYN or a pure ACK with no payload.
- Field names: `tcp.seq` is the sequence number, `tcp.ack` is the acknowledgment number, `tcp.flags` is the flag byte, and `tcp.window_size` is the receive window.
- Privileges: `curl` and `tshark` reading a PCAP need none; live capture needs root or `wireshark` group.
- Expected errors: `curl: (7) Failed to connect` means the listener is not running or a firewall blocks it; `tshark: field "tcp.window_size" isn't valid` means use the current field name from the display filter reference.
- Verification: the SYN-ACK acknowledgment must equal the client ISN plus one, and the final ACK acknowledgment must equal the server ISN plus one.

```text
# Wireshark display filters for handshake stages
tcp.flags.syn == 1 && tcp.flags.ack == 0      # initial SYN
tcp.flags.syn == 1 && tcp.flags.ack == 1      # SYN-ACK
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0   # pure ACK
tcp.flags.reset == 1                          # RST segments
tcp.port == 8000                              # all traffic for the test service
tcp.analysis.flags                            # Wireshark's expert info flags
```

Capture filters use BPF and run before storage; display filters run after capture. A capture filter of `tcp port 8000` records only that service's traffic, which keeps the capture small and easy to read.

## Scripts

This Python script uses Scapy to read a PCAP and reconstruct which three-way handshakes completed. It is read-only.

```python
#!/usr/bin/env python3
# Read-only TCP handshake completion check on a prepared capture.
from scapy.all import rdpcap, TCP

syn = set()
synack = set()
for pkt in rdpcap("tcp-handshake-anomaly.pcapng"):
    if TCP not in pkt:
        continue
    f = pkt[TCP].flags
    key = (pkt[TCP].sport, pkt[TCP].dport)
    if f.S and not f.A:
        syn.add(key)
    if f.S and f.A:
        synack.add((pkt[TCP].dport, pkt[TCP].sport))

completed = syn & synack
print(f"SYNs seen:        {len(syn)}")
print(f"SYN-ACKs seen:    {len(synack)}")
print(f"Completed:        {len(completed)}")
print(f"Incomplete SYNs:  {len(syn - synack)}")
```

Explanation: `f.S` and `f.A` test the SYN and ACK flag bits; a SYN-ACK is indexed in reverse so its ports match the original SYN. Set intersection gives completed handshakes; the difference gives incomplete ones. Run with `python3 handshake_check.py`. A high incomplete count in the prepared file is the contrived SYN-flood indicator; it is not produced by your own clean lab traffic.

## Expected Output

A clean handshake produces three frames before data flows. Illustrative:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000 | 192.168.56.20 | 192.168.56.30 | TCP | 54322 → 8000 [SYN] Seq=0 Win=64240 |
| 2 | 0.002 | 192.168.56.30 | 192.168.56.20 | TCP | 8000 → 54322 [SYN, ACK] Seq=0 Ack=1 Win=64240 |
| 3 | 0.003 | 192.168.56.20 | 192.168.56.30 | TCP | 54322 → 8000 [ACK] Seq=1 Ack=1 Win=64240 |

Wireshark shows relative sequence numbers by default, so the ISNs appear as 0. Disable this preference to see the real random values. The prepared anomaly PCAP shows many SYN frames with no corresponding SYN-ACK or ACK.

## Packet-Level Explanation

RFC 793 defines the TCP header. The minimum header is 20 bytes; options may extend it.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Source Port | 2 | Sending application's port |
| Destination Port | 2 | Receiving application's port |
| Sequence Number | 4 | Byte position of the first data byte, or the ISN in a SYN |
| Acknowledgment Number | 4 | Next expected byte from the peer, valid when ACK is set |
| Data Offset | 4 bits | Header length in 32-bit words |
| Reserved | 4 bits | Reserved for future use |
| Flags | up to 9 bits | SYN, ACK, FIN, RST, PSH, URG, ECE, CWR, NS |
| Window Size | 2 | Receive window in bytes, used for flow control |
| Checksum | 2 | Error detection over header and payload |
| Urgent Pointer | 2 | Valid only when URG is set |
| Options | variable | e.g. MSS, window scale, timestamps, SACK permitted |

In the SYN, the client sets SYN=1, ACK=0, and chooses a random ISN. In the SYN-ACK, the server sets both SYN=1 and ACK=1, chooses its own ISN, and acknowledges the client's ISN plus one. In the final ACK, SYN=0, ACK=1, and the acknowledgment is the server's ISN plus one. The Mermaid sequence below shows this exactly.

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.20
    participant S as Server 192.168.56.30
    C->>S: SYN Seq=ISN_C (ACK=0)
    S->>C: SYN-ACK Seq=ISN_S Ack=ISN_C+1
    C->>S: ACK Seq=ISN_C+1 Ack=ISN_S+1
    Note over C,S: Connection ESTABLISHED, data can flow
```

A defender expects a SYN to be followed quickly by a SYN-ACK and an ACK, with balanced conversation statistics. Abnormal activity includes a large number of SYNs with no completions (possible SYN flood, see [[SYN-Flood]]), SYN-ACKs to hosts that never sent a SYN (possible spoofed-source scanning), or an immediate RST after a SYN (possibly a closed port or a blocking firewall). Detect with the SYN-only filter and conversation statistics; mitigate with SYN cookies, rate limiting, and firewall rules discussed in [[Network-Signature-Based-Detection]]. These defences are described, not implemented, here.

## Security Analysis

The handshake reveals connection behaviour without exposing payload content, so it is useful even when applications encrypt their data. Attackers exploit its state machine: a half-open connection consumes server memory, which is the basis of SYN flooding. Defenders benefit from flow-based telemetry such as NetFlow and from IDS rules that threshold incomplete handshakes. The limitation is that natural network failures, such as a client that disconnects mid-handshake, also produce incomplete sessions, so thresholds must be tuned to a baseline to avoid false positives.

## Verification

1. In Wireshark, apply `tcp.flags.syn == 1 && tcp.flags.ack == 0` and confirm exactly one SYN for your `curl` connection.
2. Confirm the SYN-ACK's acknowledgment equals the client's ISN plus one and the final ACK's acknowledgment equals the server's ISN plus one.
3. Use Statistics → Conversations and confirm a single TCP conversation between the lab client and server.
4. Run the Python script on the prepared PCAP and confirm it reports incomplete SYNs, which your live capture does not.

## Troubleshooting

- Only two handshake packets appear: the final ACK may have no payload and be hidden by a filter that requires `tcp.len > 0`; use the pure-ACK filter above.
- Sequence numbers show as 0: Wireshark uses relative sequence numbers by default; disable under TCP preferences to see absolute ISNs.
- `curl` fails immediately: confirm the listener is running with `ss -ltnp` and that no firewall blocks TCP/8000 on the lab VMs.
- Too much traffic in the capture: use the capture filter `tcp port 8000` rather than filtering after the fact.
- Scapy script reports zero SYNs: verify the field `f.S` matches your Scapy version and that the PCAP actually contains TCP.

## Cleanup

1. Stop the `curl` process if it is still running and stop the Wireshark capture.
2. Stop the lab listener on the server with `Ctrl+C` in its terminal (or `pkill -f "http.server 8000"` on that lab VM).
3. Remove the temporary live capture if no longer needed: `rm ~/lab-captures/handshake-live.pcap`.
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no capture or listener is running with `pgrep -a tshark` and `pgrep -af http.server`.

## Questions

1. What is the purpose of the initial sequence number in a SYN?
2. Why is the SYN-ACK's acknowledgment number the client's ISN plus one?
3. Which display filter isolates the final ACK with no payload?
4. How does a SYN flood exploit the handshake state machine?
5. Why do incomplete handshakes sometimes occur without an attacker being present?

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [RFC 9293: Transmission Control Protocol (obsoletes RFC 793)](https://www.rfc-editor.org/rfc/rfc9293) — T. Eddy, IETF, August 2022, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009, Accessed 2026-11-23.
