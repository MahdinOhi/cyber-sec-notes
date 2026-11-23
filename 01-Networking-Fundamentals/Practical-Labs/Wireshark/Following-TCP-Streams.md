---
title: Following TCP Streams
aliases:
  - Follow TCP Stream Lab
  - Reassembling a TCP Conversation
  - TCP Stream Analysis
tags:
  - networking
  - wireshark
  - lab
  - tcp
  - analysis
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Following TCP Streams

> [!info]+ Key idea
>
> Follow TCP Stream gathers every packet belonging to one TCP conversation, puts the segments back in order, and shows the exchanged data as a continuous text or hex view. It turns dozens of separate packets into a readable dialogue between a client and a server.

## Objective

By the end of this lab you will reassemble a TCP conversation, interpret the client and server halves of the stream, and explain how Wireshark decides which packets belong to the same stream.

## Prerequisites

Read these theory notes first:

- [[TCP]] — sequence numbers and how data is split into segments.
- [[TCP-Three-Way-Handshake]] — the setup that starts the conversation.
- [[TCP-Connection-Termination]] — the FIN or RST exchange that ends it.
- [[HTTP]] — the application data you will read in the stream.
- [[HTTPS]] — why encrypted traffic produces unreadable stream output.

You should also be able to apply display filters from [[Applying-Display-Filters]].

## Lab Environment

Use your own machine and a local HTTP server as in [[Inspecting-HTTP-and-HTTPS]], or a capture you made earlier that contains a plain HTTP request.

> [!warning]+ Authorized use only
>
> Only follow streams in captures you made on networks you own or are authorized to monitor. Reassembled streams can contain usernames, cookies, and other private data. Store and share capture files carefully.

## Step-by-Step Procedure

1. Open a capture that contains a complete HTTP exchange, or create one: start `python3 -m http.server 8000` in a lab folder, capture on the loopback interface with the filter `tcp port 8000`, request `http://127.0.0.1:8000/`, and stop.
2. Select a packet that belongs to the HTTP conversation, preferably the GET request.
3. Right-click the packet and choose Follow → TCP Stream. Alternatively use Analyze → Follow → TCP Stream from the menu. A new window opens.
4. Read the reassembled dialogue. By default, client-to-server data appears in one colour, commonly red, and server-to-client data in another, commonly blue. The exact colours depend on your Wireshark theme.
5. Notice the drop-down labelled Stream at the top. It shows a number such as `0`. Change it to `1` if the capture contains more than one conversation and watch the content change.
6. Use the Direction buttons to view only one side, or to show both. Use the data format selector to switch between ASCII, EBCDIC, Hex, and Raw if needed.
7. Look for the request line and headers from [[HTTP]], then the status line and response headers, followed by the response body.
8. Click "Find Next" or close the stream window. Observe that Wireshark has applied the filter `tcp.stream eq 0` to the packet list, leaving only the packets of that conversation.
9. In the remaining packet list, identify the three handshake frames at the start and the FIN or RST frames at the end of the conversation.
10. Save the capture as `tcp-stream-lab.pcapng`. The stream view itself is temporary; the underlying file is unchanged.

How Wireshark groups packets is shown below.

```mermaid
flowchart TD
    A[Every TCP packet has src IP, dst IP, src port, dst port] --> B[Combine into a four-tuple]
    B --> C[Assign a stream number, starting at 0]
    C --> D[Order segments by sequence number]
    D --> E[Remove duplicate overlapping data]
    E --> F[Display as one reassembled stream]
```

A stream is therefore a logical conversation, not simply a group of packets that happen to be near each other in time.

## Commands and Filters

No special command is required to open the stream view. To create a fresh HTTP conversation in the lab:

```bash
# Start a local server in a lab folder, stop with Ctrl+C
python3 -m http.server 8000        # Linux and macOS
python -m http.server 8000         # Windows

# In another terminal, make one request
curl http://127.0.0.1:8000/
```

Display filters used in this lab:

```text
tcp.stream eq 0                       # show only conversation number 0
tcp.stream eq 1                       # show the next conversation
http                                  # show decoded HTTP packets
http.request.method == "GET"          # show GET requests
tcp.flags.fin==1                      # show connection teardown frames
tcp.flags.reset==1                    # show aborted connections
tcp && ip.addr==127.0.0.1             # TCP traffic for one host
```

A stream index is assigned in the order Wireshark first sees each conversation. Stream 0 is not always the one you care about, so check the Info column or the stream view before assuming.

## Expected Observations

In the packet list after following a stream, you see a sequence such as:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 12 | 0.100 | 127.0.0.1 | 127.0.0.1 | TCP | 54322 → 8000 [SYN] |
| 13 | 0.100 | 127.0.0.1 | 127.0.0.1 | TCP | 8000 → 54322 [SYN, ACK] |
| 14 | 0.100 | 127.0.0.1 | 127.0.0.1 | TCP | 54322 → 8000 [ACK] |
| 15 | 0.101 | 127.0.0.1 | 127.0.0.1 | HTTP | GET / HTTP/1.1 |
| 16 | 0.102 | 127.0.0.1 | 127.0.0.1 | TCP | 8000 → 54322 [ACK] |
| 17 | 0.103 | 127.0.0.1 | 127.0.0.1 | HTTP | HTTP/1.1 200 OK |
| 18 | 0.110 | 127.0.0.1 | 127.0.0.1 | TCP | 8000 → 54322 [FIN, ACK] |

The stream window shows the data from frames 15 and 17 joined together. The client half contains text like:

```text
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: curl/8.0
```

The server half contains `HTTP/1.1 200 OK`, several headers, and the response body. The ACK frames do not add text, so they do not appear as separate lines in the stream view even though they remain in the packet list.

If you follow an HTTPS stream instead, you see binary-looking encrypted data and no readable HTTP. That is expected: [[HTTPS]] encrypts the application layer, and the stream tool cannot decrypt it without keys.

## Explanation of Results

Wireshark identifies a TCP conversation with a four-tuple: source IP, source port, destination IP, and destination port. Every packet with those values, in either direction, receives the same stream number. This is why changing the Stream drop-down switches to a completely different conversation, and why the tool still works for connections that span many packets and several seconds.

Once packets are grouped, Wireshark orders segments by their sequence numbers and removes bytes that were duplicated by retransmission. The result is the original byte stream as the application saw it, which is why the HTTP text appears cleanly even though the network delivered it in pieces. [[TCP]] explains segmentation and sequencing, and [[TCP-Connection-Termination]] explains the FIN frames you saw at the end.

The stream window is a presentation feature. It does not change the capture, and the `tcp.stream eq 0` filter it applies is just a normal display filter. That is why closing the window and clearing the filter brings all packets back.

> [!tip]+ When a stream looks wrong
>
> If the stream view shows garbled text or stops early, check for retransmissions and out-of-order packets with [[Understanding-TCP-Retransmissions]]. Missing segments leave gaps in the reassembled data. Also check that you selected a packet from the correct conversation when you opened the stream.

## Learning Outcomes

- [ ] Reassembled a TCP conversation with Follow TCP Stream.
- [ ] Identified the client half and server half of the dialogue.
- [ ] Explained the four-tuple and stream numbering.
- [ ] Recognised the handshake and teardown frames around the data.
- [ ] Described why HTTPS streams are not readable.

## References

- [Wireshark User Guide: Following Protocol Streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) — official instructions for the Follow Stream feature.
- [Wireshark Wiki: TCP Reassembly](https://wiki.wireshark.org/TCP_Reassembly) — how Wireshark rebuilds ordered data from segments.
- [Wireshark User Guide: Packet Reassembly](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvReassemblySection.html) — general reassembly concepts.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — current specification of sequence numbers and connection behaviour.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — the format of the HTTP messages in the stream.
