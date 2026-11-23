---
title: Analyzing TCP Three-Way Handshake
aliases:
  - TCP Handshake Lab
  - Observing SYN SYN-ACK ACK
  - TCP Connection Setup in Wireshark
tags:
  - networking
  - wireshark
  - lab
  - tcp
  - transport-layer
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing TCP Three-Way Handshake

> [!info]+ Key idea
>
> Before TCP sends data it agrees on initial sequence numbers with a three-message handshake: SYN, SYN-ACK, and ACK. Reading those three frames in Wireshark shows exactly how a reliable connection starts and why the acknowledgment numbers are one greater than the sequence numbers.

## Objective

By the end of this lab you will capture a TCP connection from its first packet, identify the SYN, SYN-ACK, and ACK frames, and explain the sequence and acknowledgment numbers in each one.

## Prerequisites

Read these theory notes first:

- [[TCP]] — the full protocol explanation, including the header layout.
- [[TCP-Three-Way-Handshake]] — the dedicated handshake explanation.
- [[Transport-Layer]] — where TCP sits in the layered model.
- [[TCP-vs-UDP]] — why TCP needs a handshake and UDP does not.
- [[Ports-and-Port-Numbers]] — what the source and destination port fields mean.

You should also be able to start a capture and apply display filters from earlier labs.

## Lab Environment

Use your own machine on your own network, or a personal VM. You will open a plain HTTP connection to a host you control or to a site you are authorized to test. A local service is ideal because it keeps traffic inside the lab.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Do not scan or probe systems you do not control. This lab makes a single normal connection, which is safe, but the same SYN packet is also the basis of port scanning, so keep the activity limited to your own lab target.

## Step-by-Step Procedure

1. Choose a target. The simplest option is a local web service, for example a Python HTTP server you start yourself. Run `python3 -m http.server 8000` in a lab folder on Linux or macOS, or `python -m http.server 8000` on Windows.
2. In Wireshark, open Capture → Options, select the loopback interface (called `lo` on Linux or "Adapter for loopback traffic capture" on Windows) because the client and server are on the same machine, set the capture filter to `tcp port 8000`, and click Start. If you connect to a remote lab server instead, use your normal network interface.
3. Make one connection. If you started the Python server, open `http://127.0.0.1:8000/` in a browser. Alternatively run `curl http://127.0.0.1:8000/` from a terminal.
4. Stop the capture after the page loads.
5. In the display filter bar enter `tcp.flags.syn==1 && tcp.flags.ack==0` and press Enter. This shows only the initial SYN frame.
6. Select that frame and expand "Transmission Control Protocol" in the details pane. Note the source port, destination port, sequence number, and flag bits.
7. Clear the filter and enter `tcp.flags.syn==1 && tcp.flags.ack==1`. This shows the SYN-ACK frame. Compare its acknowledgment number with the SYN's sequence number.
8. Use `tcp.flags.ack==1 && tcp.flags.syn==0 && tcp.len==0` to find pure acknowledgment frames, including the third handshake packet. Note that this filter also matches later ACKs and the final teardown.
9. To see the whole conversation together, right-click a handshake frame and choose Follow → TCP Stream, then close that window. The three setup frames remain in the packet list.
10. Save the capture as `tcp-handshake-lab.pcapng`.

The handshake sequence is shown below. Wireshark displays relative sequence numbers by default, so the SYN starts at 0 rather than showing a large random absolute value.

```mermaid
sequenceDiagram
    participant C as Client (ephemeral port)
    participant S as Server (port 8000)
    C->>S: SYN, seq=0, flags=SYN<br/>window=64240, MSS=1460
    S->>C: SYN-ACK, seq=0, ack=1, flags=SYN+ACK<br/>window=64240, MSS=1460
    C->>S: ACK, seq=1, ack=1, flags=ACK
    Note over C,S: Connection is established, data can now flow
```

The acknowledgment value of 1 means "I have received everything up to sequence number 0, so I am ready for byte 1". TCP acknowledgments count bytes, not packets.

## Commands and Filters

Lab-only command to start a simple local server:

```bash
# Python 3, run from the folder you want to share, then press Ctrl+C to stop
python3 -m http.server 8000        # Linux and macOS
python -m http.server 8000         # Windows
```

This opens a listening TCP socket on port 8000 on your own machine. It is safe in an isolated lab. Do not expose it to the internet.

Capture filter in BPF syntax:

```text
tcp port 8000                      # record only TCP packets using port 8000
tcp                                # record all TCP packets
host 127.0.0.1 and tcp             # record TCP traffic to or from loopback
```

Display filters in Wireshark syntax:

```text
tcp                                          # show all TCP packets
tcp.flags.syn==1 && tcp.flags.ack==0         # SYN only, the first handshake frame
tcp.flags.syn==1 && tcp.flags.ack==1         # SYN-ACK only, the second frame
tcp.flags.ack==1 && tcp.flags.syn==0         # ACK without SYN
tcp.flags.reset==1                           # RST frames, which abort a connection
tcp.flags.fin==1                             # FIN frames, used in orderly teardown
tcp.stream eq 0                              # show one TCP conversation
tcp.window_size == 64240                     # frames advertising a specific window
```

The flag comparisons work because Wireshark exposes each TCP flag as a boolean field with a value of 0 or 1. Combining them with `&&` lets you isolate a single step of the handshake.

## Expected Observations

The packet list should begin with three frames like these:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000000 | 127.0.0.1 | 127.0.0.1 | TCP | 54321 → 8000 [SYN] Seq=0 Win=64240 Len=0 MSS=1460 |
| 2 | 0.000112 | 127.0.0.1 | 127.0.0.1 | TCP | 8000 → 54321 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 |
| 3 | 0.000203 | 127.0.0.1 | 127.0.0.1 | TCP | 54321 → 8000 [ACK] Seq=1 Ack=1 Win=64240 Len=0 |

If you connect to a remote server the addresses differ, but the pattern is identical. Note that the source and destination ports swap in the reply: the client uses a temporary port such as 54321 and the server uses port 8000.

In the details pane of the SYN frame, expand the Flags line. You will see bit fields such as `Acknowledgment: Not set`, `Syn: Set`, and reserved bits. The header also contains a window size, a checksum, and options such as maximum segment size (MSS, the largest chunk of data the sender accepts) and window scaling (a multiplier that allows larger receive windows).

In the SYN-ACK frame the Ack field is set to 1 because the server has received the client's SYN. Strictly, a SYN consumes one sequence number, so the next expected byte is initial sequence number plus one. Wireshark's relative numbering hides the large random absolute number and starts counting at zero, which makes the arithmetic easy to follow.

> [!note]+ Absolute versus relative numbers
>
> The real initial sequence number is a random 32-bit value chosen to make sequence prediction hard. Wireshark shows relative numbers by default. To see the real values, open Edit → Preferences → Protocols → TCP and switch off "Relative sequence numbers".

## Explanation of Results

TCP is a reliable transport protocol, so both sides must agree on where the byte stream starts before either sends data. The SYN frame announces the client's initial sequence number. The SYN-ACK does two things at once: it acknowledges the client's SYN and announces the server's own initial sequence number. The final ACK acknowledges the server's SYN. Only after that third frame is the connection in the established state, as described in [[TCP-Three-Way-Handshake]].

The port numbers identify the two ends of the connection. The client picks an ephemeral port and the server listens on a well-known or configured port, which is the socket concept explained in [[Ports-and-Port-Numbers]]. Together the two IP addresses and two ports form a four-tuple that uniquely identifies the connection.

The window size and MSS options are part of flow control and segment sizing. They tell each side how much data the other may send before receiving an acknowledgment, a mechanism covered in [[TCP-Flow-Control]]. Because every flag and number in the handshake has a defined purpose, an attacker can infer a lot from it, which is why handshake patterns are also used in scanning. Keep your observations in the lab as described above.

## Learning Outcomes

- [ ] Captured a complete TCP connection from the first SYN frame.
- [ ] Identified SYN, SYN-ACK, and ACK using flag-based display filters.
- [ ] Explained why the acknowledgment number is one greater than the received sequence number.
- [ ] Described the role of source and destination ports in the four-tuple.
- [ ] Distinguished relative sequence numbers from absolute sequence numbers.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — the original TCP specification, including the three-way handshake.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — the current consolidated TCP specification, which obsoletes RFC 793.
- [Wireshark Wiki: TCP](https://wiki.wireshark.org/TCP) — TCP display filters and handshake examples.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — display filter syntax and protocol preferences.
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — authoritative port assignments.
