---
title: Analyzing TCP Retransmissions
aliases:
  - TCP Retransmission Lab
  - Retransmission Analysis
  - TCP Dup ACK Analysis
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

# Analyzing TCP Retransmissions

> [!info]+ Key idea
>
> TCP recovers lost data by retransmitting segments after a timer expires or after three duplicate acknowledgments arrive. Wireshark labels these events explicitly, so a defender can measure loss and distinguish harmless packet loss from patterns that suggest congestion, a failing link, or deliberate traffic manipulation.

## Title

Analyzing TCP Retransmissions and Duplicate Acknowledgments in a Lab Capture

## Objective

You will study prepared captures containing TCP retransmissions, duplicate ACKs, fast retransmissions, and out-of-order segments. You will identify the TCP fields that let Wireshark recognise each condition, measure the retransmission rate, and explain what a defender sees when loss is normal versus when it is suspicious.

## Difficulty

Intermediate to Advanced. You should understand the TCP header and three-way handshake before starting.

## Learning Outcomes

- [ ] Identify Wireshark's expert-info labels for retransmission, duplicate ACK, fast retransmission, and out-of-order segments.
- [ ] Explain how the retransmission timer and duplicate ACKs trigger recovery, referencing RFC 6298 and RFC 1122.
- [ ] Read sequence numbers, acknowledgment numbers, and SACK options to reconstruct what was lost.
- [ ] Apply display filters that isolate each retransmission condition.
- [ ] Compute a simple retransmission rate and interpret it as a defender.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[TCP]] and [[TCP-Retransmission]] — the theory notes for reliability and recovery.
- [[TCP-Three-Way-Handshake]] — sequence and acknowledgment fundamentals.
- The handshake lab in this directory for Wireshark flag filters.
- Basic familiarity with hexadecimal and ratios.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Show expert info and retransmission labels | Installed on the analysis VM |
| `tshark` | Count retransmission events in a PCAP | From the `wireshark` package |
| `capinfos` | Report capture duration and packet totals | From the `wireshark` package |
| Python 3.11+ | Compute a retransmission rate | Installed on the analysis VM |

## Lab Environment

Use one analysis VM with two prepared captures: `tcp-loss-clean.pcapng` (a short transfer with minor, realistic loss) and `tcp-loss-heavy.pcapng` (a contrived high-loss transfer). Optionally, on the isolated lab network only, you may generate controlled loss between your own two VMs using Linux `tc netem`, but the prepared files are sufficient and preferred. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Analyse prepared PCAPs offline. If you use `tc netem`, apply it only to your own lab interface on an isolated host-only network and remove it during cleanup. Never shape or inject loss on a production interface, never scan public IPs, never intercept third-party traffic, and never bridge the lab to production.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark + tshark"]
    C["Client VM 192.168.56.20<br/>optional test transfer"]
    S["Server VM 192.168.56.30<br/>optional test service"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAPs<br/>clean and heavy loss"]
    A --- SW
    C --- SW
    S --- SW
    P -.->|"primary offline analysis"| A
```

The prepared captures are the primary evidence; the two VMs are only needed if you choose the optional live loss emulation. No traffic leaves the isolated segment.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Offline analysis host | 192.168.56.10 | 02:00:00:00:00:0A | Runs Wireshark and Python |
| Client VM | Optional transfer source | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Server VM | Optional transfer receiver | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

The prepared PCAPs use the same lab addresses so they are consistent with this plan.

## Safety Requirements

- Use only isolated lab VMs and prepared PCAPs.
- Snapshot all VMs before the lab; restore them during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never intercept third-party traffic, never bridge the lab to production.
- If you use `tc netem`, apply it only to the lab interface and always remove it with the documented cleanup command.
- Do not replay a high-loss capture onto a live network.

## Initial Configuration

1. Start the analysis VM, copy both prepared PCAPs into `~/lab-captures/`, and verify them with `capinfos ~/lab-captures/tcp-loss-clean.pcapng`.
2. Note each file's packet count and capture duration from `capinfos`; you will need them for the rate calculation.
3. On the analysis VM, open Wireshark and set TCP preferences to show relative sequence numbers (the default) so comparisons are easy.
4. Optional: start the client and server VMs and confirm they can reach each other with a single `ping -c 2 192.168.56.30` from the client.

## Step-by-Step Procedure

1. Open `tcp-loss-clean.pcapng` in Wireshark.
2. Open Analyze → Expert Information and note the counts under Errors, Warnings, and Notes. Retransmissions appear as warnings or notes depending on severity.
3. Apply the display filter `tcp.analysis.retransmission` and examine one flagged segment. Record its sequence number and compare it with the earlier segment carrying the same sequence number.
4. Apply `tcp.analysis.duplicate_ack` and observe the repeated acknowledgment number. Confirm a duplicate ACK acknowledges the same next expected byte.
5. Apply `tcp.analysis.fast_retransmission` and confirm it follows three duplicate ACKs.
6. Apply `tcp.analysis.out_of_order` and explain how a later segment arrived before an earlier one.
7. Repeat steps 3 to 6 on `tcp-loss-heavy.pcapng` and compare the counts.
8. Use `tshark` to count each event type in both files, then compute the retransmission rate as retransmissions divided by total packets.
9. Write a short conclusion: which file looks like ordinary loss and which looks abnormal, and why.

## Commands

```bash
# Summarise each prepared capture (packet count and duration)
capinfos ~/lab-captures/tcp-loss-clean.pcapng ~/lab-captures/tcp-loss-heavy.pcapng

# Count retransmissions in the clean capture
tshark -r ~/lab-captures/tcp-loss-clean.pcapng \
  -Y "tcp.analysis.retransmission" | wc -l

# Count each recovery event in the heavy-loss capture
for f in retransmission duplicate_ack fast_retransmission out_of_order lost_segment; do
  n=$(tshark -r ~/lab-captures/tcp-loss-heavy.pcapng \
       -Y "tcp.analysis.$f" | wc -l)
  echo "$f: $n"
done

# Show sequence and acknowledgment numbers for flagged segments
tshark -r ~/lab-captures/tcp-loss-heavy.pcapng \
  -Y "tcp.analysis.retransmission || tcp.analysis.duplicate_ack" -T fields \
  -e frame.number -e tcp.seq -e tcp.ack -e tcp.analysis.flags
```

Purpose and syntax:

- `capinfos` reports file metadata including packet count and capture duration; use these as the denominator for your rate.
- `tshark -Y "tcp.analysis.<name>"` selects segments Wireshark's expert engine has labelled; `wc -l` counts the matching lines.
- `tcp.analysis.retransmission` marks a segment resent after a timer or fast-retransmit trigger; `duplicate_ack` marks a repeated ACK; `fast_retransmission` marks a retransmission after three duplicate ACKs; `out_of_order` marks a segment arriving after a later one.
- `tcp.analysis.flags` prints all expert flags for a frame in one field, useful for verification.
- Privileges: all commands here read files and need none.
- Expected errors: `tshark: field "tcp.analysis.duplicate_ack" isn't valid` indicates an older Wireshark; check the display filter reference for the exact name.
- Verification: the sequence number of a retransmitted segment should match an earlier segment; a duplicate ACK's acknowledgment number should repeat.

```text
# Wireshark display filters for loss analysis
tcp.analysis.retransmission          # all retransmissions
tcp.analysis.fast_retransmission     # retransmissions after 3 duplicate ACKs
tcp.analysis.duplicate_ack           # duplicate acknowledgments
tcp.analysis.out_of_order            # reordered segments
tcp.analysis.lost_segment            # gap detected in sequence space
tcp.analysis.spurious_retransmission # retransmission of data already acknowledged
tcp.options.sack                     # segments carrying Selective Acknowledgment
```

These are display filters and can be changed freely. A capture filter cannot detect retransmission because that judgement requires seeing multiple packets over time.

Optional live loss emulation, only on the isolated lab interface (never on a production adapter):

```bash
# Add 10% packet loss on the lab interface of the lab VM (requires root)
sudo tc qdisc add dev eth0 root netem loss 10%

# Verify the qdisc is present
tc qdisc show dev eth0

# Rollback immediately after the test
sudo tc qdisc del dev eth0 root netem
```

Purpose: `tc qdisc add dev <iface> root netem loss <percent>` inserts a network emulator queue discipline that randomly drops packets, producing genuine retransmissions between your own VMs. It requires root and affects only that lab interface. If you see `RTNETLINK answers: File exists`, remove the existing qdisc first with the rollback command. Never use this outside the isolated lab, and always run the rollback.

## Scripts

This Python script uses Scapy to count retransmissions by detecting repeated sequence numbers in one TCP direction. It reads a file only.

```python
#!/usr/bin/env python3
# Read-only retransmission estimate from a prepared PCAP.
from collections import Counter
from scapy.all import rdpcap, TCP, IP

for filename in ("tcp-loss-clean.pcapng", "tcp-loss-heavy.pcapng"):
    seen = Counter()
    for pkt in rdpcap(filename):
        if TCP in pkt and IP in pkt:
            direction = (pkt[IP].src, pkt[IP].dst, pkt[TCP].sport, pkt[TCP].dport)
            seen[(direction, pkt[TCP].seq)] += 1
    repeats = sum(v - 1 for v in seen.values() if v > 1)
    print(f"{filename}: repeated sequence occurrences = {repeats}")
```

Explanation: `rdpcap` reads the capture without network access; the tuple `direction` keeps the two flow directions separate; `Counter` counts how often each sequence number appears in each direction. Any count greater than one suggests a retransmission. Run with `python3 retrans_count.py`. This is a simple estimate: TCP can legitimately reuse a sequence number for a SYN or after a long idle period, so compare the result with Wireshark's expert info rather than treating it as exact.

## Expected Output

Illustrative expert-info summary for the clean capture:

| Category | Event | Count |
|---|---|---|
| Note | Retransmission | 3 |
| Note | Duplicate ACK | 6 |
| Note | Fast retransmission | 1 |
| Note | Out-of-order segment | 2 |

For the heavy capture, the same rows show much larger counts and repeated `tcp.analysis.lost_segment` flags. A retransmission rate below a few percent is typical of ordinary loss on a clean local network; a much higher rate in the contrived file is the abnormal case you are learning to recognise. Exact numbers depend on the prepared files and will vary; label all figures as illustrative.

## Packet-Level Explanation

The TCP header fields that matter for retransmission analysis are a subset of RFC 793 plus extensions from later RFCs.

| Field / option | Size | Relevance to loss |
|---|---|---|
| Sequence Number | 4 bytes | Identifies the byte position; a repeat signals retransmission |
| Acknowledgment Number | 4 bytes | Next expected byte; a repeat signals a duplicate ACK |
| SYN / ACK / FIN flags | 1 bit each | Control segments consume one sequence number |
| Window Size | 2 bytes | Receive capacity; a shrinking window can cause loss |
| SACK option (RFC 2018) | variable | Tells the sender exactly which blocks arrived, speeding recovery |
| Timestamp option (RFC 7323) | 10 bytes | Helps calculate round-trip time and avoid sequence-number ambiguity |
| Checksum | 2 bytes | A failed checksum causes the receiver to discard a segment, which looks like loss |

RFC 6298 specifies the retransmission timer: the sender computes a smoothed round-trip time and a retransmission timeout (RTO), starts a timer for each outstanding segment, and retransmits the oldest unacknowledged segment when the timer expires, doubling the RTO after each further timeout (exponential backoff). RFC 1122 and RFC 5681 define fast retransmit: three duplicate ACKs strongly suggest a single lost segment, so the sender retransmits immediately without waiting for the RTO.

```mermaid
sequenceDiagram
    participant S as Sender 192.168.56.20
    participant R as Receiver 192.168.56.30
    S->>R: Seq=1000 data (lost)
    S->>R: Seq=1100 data
    R->>S: ACK=1000 (dup 1)
    S->>R: Seq=1200 data
    R->>S: ACK=1000 (dup 2)
    R->>S: ACK=1000 (dup 3)
    S->>R: Seq=1000 retransmitted (fast retransmit)
    R->>S: ACK=1300 (cumulative ACK)
```

A defender expects a low, steady retransmission rate that matches normal link quality. Abnormal patterns include a high rate on one link (possible congestion or a failing cable), repeated retransmissions to the same destination (possible an attacker overwhelming a link, see [[SYN-Flood]] for related state exhaustion), or retransmissions with mismatched data for the same sequence number (a serious sign of an in-path injector). Detect with the filters above and by trending rates over time. Mitigate by fixing physical issues, tuning queues, rate limiting, or investigating a possible man-in-the-middle with [[Man-in-the-Middle-Attacks]]; the capture alone cannot prove intent.

## Security Analysis

Retransmissions are primarily a network-health signal, but they have security relevance. A deliberate attacker can cause loss by flooding a link, and an in-path device can modify or drop selected segments, producing a distinctive retransmission and checksum pattern. Defenders use expert info and flow telemetry to spot these patterns early. The limitation is that loss is common and ambiguous: wireless interference, congestion, and misconfigured queues all look similar, so a baseline per link is essential before treating a change as an incident.

## Verification

1. In Wireshark, apply `tcp.analysis.retransmission` and confirm the flagged segment's sequence number matches an earlier segment.
2. Confirm a `tcp.analysis.fast_retransmission` appears after three `tcp.analysis.duplicate_ack` events in the heavy capture.
3. Compare `tshark` counts with the Expert Information window; they should agree within the difference caused by filter scope.
4. Run the Python script and confirm the heavy capture has more repeated sequence occurrences than the clean one.
5. If you used `tc netem`, run `tc qdisc show dev eth0` after cleanup and confirm only the default qdisc remains.

## Troubleshooting

- No retransmission labels appear: Wireshark needs to see both directions; a one-way capture cannot detect a duplicate ACK.
- Expert info counts differ from `tshark`: the two may use different filter scopes or Wireshark versions; note the version used.
- Sequence numbers make no sense: relative sequence numbers are enabled; disable them for absolute values.
- `tc qdisc add` fails: a qdisc already exists; remove it first with the rollback command.
- Python reports repeats even in the clean file: SYN and FIN flag reuse can inflate the count; cross-check with Wireshark.

## Cleanup

1. Close both captures in Wireshark and stop any live capture.
2. If you used `tc netem`, run `sudo tc qdisc del dev eth0 root netem` on the lab VM and verify with `tc qdisc show dev eth0`.
3. Remove temporary files you created: `rm ~/lab-captures/*.pcap` (keep the prepared `.pcapng` files).
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no capture process is running with `pgrep -a tshark` and `pgrep -a tcpdump`.

## Questions

1. What two events can trigger a TCP retransmission?
2. Why does the receiver send three duplicate ACKs before the sender retransmits immediately?
3. What does the SACK option add to loss recovery?
4. Why is a high retransmission rate on a single link ambiguous evidence of an attack?
5. How would you verify that a `tc netem` change was fully removed?

## References

- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298) — P. Karn, C. Partridge, G. Fairhurst, IETF, June 2011, Accessed 2026-11-23.
- [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681) — M. Allman, V. Paxson, E. Blanton, IETF, September 2009, Accessed 2026-11-23.
- [RFC 2018: TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018) — M. Mathis, J. Mahdavi, S. Floyd, A. Romanow, IETF, October 1996, Accessed 2026-11-23.
- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — R. Braden (Editor), IETF, October 1989, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Linux `tc` man page](https://man7.org/linux/man-pages/man8/tc.8.html) — Linux man-pages project, current, Accessed 2026-11-23.
