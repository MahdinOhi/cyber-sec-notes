---
title: Understanding TCP Retransmissions
aliases:
  - TCP Retransmission Lab
  - Detecting Retransmissions in Wireshark
  - TCP Analysis Flags
tags:
  - networking
  - wireshark
  - lab
  - tcp
  - troubleshooting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Understanding TCP Retransmissions

> [!info]+ Key idea
>
> TCP recovers from lost packets by sending the same data again. Wireshark detects this by watching sequence numbers and labels the affected frames, so a single filter can show you where a transfer stalled and how the connection recovered.

## Objective

By the end of this lab you will find retransmitted segments in a capture, interpret Wireshark's analysis labels, and explain what triggers a retransmission and a duplicate acknowledgment.

## Prerequisites

Read these theory notes first:

- [[TCP]] — sequence numbers and acknowledgments.
- [[TCP-Retransmission]] — the dedicated retransmission explanation.
- [[TCP-Flow-Control]] — how windows limit the sender.
- [[TCP-Congestion-Control]] — how loss changes the sending rate.
- [[TCP-Three-Way-Handshake]] — the connection setup you will see before the data.

You should also be able to apply display filters and read Expert Information.

## Lab Environment

The most reliable approach is to use a prepared capture that already contains loss, available from the Wireshark Sample Captures wiki. If you prefer to create your own, use a personal Linux VM and add a small amount of network loss with `tc netem` on that VM only, then remove it afterwards.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Artificially adding packet loss on a network you do not control would degrade service for other users, so the `tc` command below is strictly lab-only on your own machine or VM. The prepared capture option avoids this entirely and is recommended.

## Step-by-Step Procedure

1. Obtain a capture containing retransmissions, or create one. For the do-it-yourself option on a Linux VM, run the `tc` command from the Commands section to add 5 percent loss to a test interface, transfer a file over TCP, then remove the rule immediately.
2. If you created loss, start Wireshark with a capture filter of `tcp` on the affected interface, generate a moderate file transfer to a host you control, then stop the capture.
3. Type `tcp.analysis.retransmission` in the display filter bar and press Enter.
4. Select the first matching frame. In the Info column you will see a label such as `[TCP Retransmission]`.
5. In the details pane expand "Transmission Control Protocol" and compare the sequence number with the earlier original frame of the same data. With relative sequence numbers enabled they should match, which is how Wireshark knows it is a retransmission.
6. Check the Time column. The gap between the original and the retransmission is the retransmission timeout or the fast retransmit delay.
7. Clear the filter and enter `tcp.analysis.duplicate_ack`. Examine the sequence and acknowledgment numbers. Duplicate ACKs usually report the same missing byte repeatedly.
8. Open Analyze → Expert Information. Sort by Severity and look under Warnings and Notes for entries about retransmissions, duplicate ACKs, and out-of-order packets.
9. Try `tcp.analysis.fast_retransmission` and `tcp.analysis.out_of_order` to see the related categories.
10. Save the capture as `tcp-retransmission-lab.pcapng`.

The recovery pattern is shown below. Three duplicate ACKs usually trigger a fast retransmit before the timeout expires.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Segment with seq=1000 (lost)
    S->>R: Segment with seq=2000
    R->>S: ACK ack=1000 (missing byte)
    S->>R: Segment with seq=3000
    R->>S: ACK ack=1000 (duplicate 1)
    S->>R: Segment with seq=4000
    R->>S: ACK ack=1000 (duplicate 2)
    R->>S: ACK ack=1000 (duplicate 3)
    S->>R: Fast retransmit of seq=1000
    R->>S: ACK ack=5000 (all data received)
```

The repeated acknowledgment of byte 1000 tells the sender exactly which segment is missing.

## Commands and Filters

Lab-only command on your own Linux VM. Replace `eth0` with your interface name and remove the rule as soon as the test is done:

```bash
# Add 5 percent packet loss on a lab interface only
sudo tc qdisc add dev eth0 root netem loss 5%

# Remove the rule immediately after the test
sudo tc qdisc del dev eth0 root
```

The `netem loss 5%` setting drops roughly one packet in twenty in each direction. Check the interface name with `ip link` first. This changes only your VM's queueing discipline, not any remote system, but it does affect everything leaving that interface, so isolate the VM.

Display filters in Wireshark syntax:

```text
tcp.analysis.retransmission           # frames Wireshark marks as retransmissions
tcp.analysis.fast_retransmission      # retransmissions triggered by duplicate ACKs
tcp.analysis.duplicate_ack            # repeated acknowledgments of the same byte
tcp.analysis.out_of_order             # segments arriving in the wrong order
tcp.analysis.spurious_retransmission  # retransmission of data already acknowledged
tcp.analysis.flags                    # every frame with an analysis flag
tcp.analysis.retransmission && ip.addr==192.168.1.10   # restrict to one host
```

There is no capture filter that finds retransmissions. Retransmission detection requires comparing sequence numbers across the conversation, which only Wireshark's analysis engine can do after capture. A capture filter such as `tcp` simply records every TCP segment.

## Expected Observations

A retransmission frame in the packet list looks like:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 42 | 1.204 | 192.168.1.10 | 192.168.1.20 | TCP | [TCP Retransmission] 54321 → 80 [PSH, ACK] Seq=1000 Ack=1 Len=1460 |
| 43 | 1.208 | 192.168.1.20 | 192.168.1.10 | TCP | 80 → 54321 [ACK] Seq=1 Ack=2460 Len=0 |

Frame 42 repeats data that an earlier frame already carried, and frame 43 acknowledges it. In the details pane, Wireshark adds a line under the TCP header explaining why it flagged the frame, for example "This frame is a (suspected) retransmission" with the sequence number of the original frame.

Duplicate ACK frames show the same acknowledgment number several times in a row with no new data acknowledged. In Expert Information you should see categories such as "Retransmission" and "Duplicate ACK" with counts, which is often faster than reading individual packets when troubleshooting a user complaint about a slow transfer.

> [!note]+ Spurious retransmissions
>
> Not every retransmission means real loss. If an acknowledgment is delayed, the sender may time out and resend data that actually arrived. Wireshark labels this `[TCP Spurious Retransmission]`. Large gaps in timestamps can also be caused by pausing a capture or by virtual machine clock issues, so check the context before blaming the network.

## Explanation of Results

TCP provides reliable delivery by numbering every byte and expecting acknowledgments, as described in [[TCP]]. When a segment is lost, the receiver keeps acknowledging the last byte it got, and the sender notices the gap. There are two main recovery paths, both covered in [[TCP-Retransmission]]:

- Retransmission timeout: the sender waits for a calculated timer, called the retransmission timeout, and resends if no acknowledgment arrives. RFC 6298 defines how this timer is computed from measured round-trip times.
- Fast retransmit: three duplicate acknowledgments strongly suggest a single lost segment, so the sender resends immediately instead of waiting for the timer.

[[TCP-Congestion-Control]] explains why loss also reduces the sender's rate: TCP treats loss as a sign of congestion and shrinks its congestion window, which is why a lossy transfer slows down noticeably. [[TCP-Flow-Control]] is a related but different mechanism based on the receiver's advertised window, not on loss.

Wireshark's labels are inferences from sequence numbers and timing, not facts sent by the hosts. That is why some entries say "suspected". Use them as leads, then confirm by comparing the original and retransmitted frames.

## Learning Outcomes

- [ ] Located retransmissions with a Wireshark analysis display filter.
- [ ] Interpreted the `[TCP Retransmission]` label and matching sequence numbers.
- [ ] Explained duplicate ACKs and the fast retransmit trigger.
- [ ] Used Expert Information to summarize TCP problems.
- [ ] Explained why congestion control slows a transfer after loss.

## References

- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298) — how the retransmission timeout is calculated.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — current TCP specification, including fast retransmit and recovery.
- [Wireshark Wiki: TCP](https://wiki.wireshark.org/TCP) — analysis flags and example captures.
- [Wireshark Wiki: SampleCaptures](https://wiki.wireshark.org/SampleCaptures) — prepared captures containing retransmissions.
- [Wireshark User Guide: Expert Information](https://www.wireshark.org/docs/wsug_html_chunked/) — interpreting analysis categories.
