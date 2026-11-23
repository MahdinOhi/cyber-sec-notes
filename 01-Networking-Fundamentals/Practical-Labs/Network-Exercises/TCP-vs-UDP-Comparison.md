---
title: TCP vs UDP Comparison — Exercises
aliases:
  - TCP vs UDP Exercises
  - TCP and UDP Comparison Practice
  - Transport Protocol Practice Problems
tags:
  - networking
  - exercises
  - transport-layer
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP vs UDP Comparison — Exercises

> [!info]+ Key idea
>
> These exercises help you decide whether an application should use TCP or UDP and explain why. The choice comes down to one question: does the application need guaranteed, ordered delivery, or does it prefer low delay and can tolerate some loss? Review [[TCP-vs-UDP]], [[TCP]], and [[UDP]] first.

## Instructions

Write your answer to every question before reading the Solutions section. The solutions are kept separate so you can score yourself honestly.

1. For each scenario, state TCP or UDP, then give one reason based on the application's needs.
2. For header and behavior questions, be precise: name the field or mechanism involved.
3. Some real protocols use both TCP and UDP for different tasks. If you believe that is the case, say which task uses which.
4. Work through Foundation, then Intermediate, then Challenge. Do not check answers until you finish a group.
5. When reviewing, focus on the reasoning. Memorising a list of ports is less useful than understanding why the transport protocol was chosen.

> [!note]+ The one-sentence rule
>
> TCP is connection-oriented, reliable, and ordered. UDP is connectionless, fast, and does not guarantee delivery. Everything else follows from that. See [[TCP-vs-UDP]].

---

## Questions

### Foundation

1. For each application, choose TCP or UDP and explain why: a, loading a web page over HTTPS; b, a DNS lookup for a single hostname; c, sending an email with SMTP; d, a Voice over IP (VoIP) call; e, downloading a file with FTP.

2. Which transport protocol performs a three-way handshake before sending data? Name the three flags in order.

3. Which protocol retransmits lost data automatically? Which one simply carries on if a packet is lost?

4. State the minimum header size of a TCP segment and a UDP datagram in bytes. Which one is larger, and what features cause the difference?

5. Which protocol provides flow control (a mechanism that stops a fast sender overwhelming a slow receiver)? Name the technique it uses.

6. Do TCP and UDP both use checksums? Explain any difference between IPv4 and IPv6.

### Intermediate

7. A student says "UDP is unreliable, so it is a bad protocol." Explain why this is a misunderstanding. Give two applications where UDP is the better choice.

8. DNS normally uses UDP on port 53, but it can also use TCP on port 53. Give two situations where DNS switches to TCP.

9. You capture two packets from the same host. One has a 20-byte transport header with sequence and acknowledgement numbers. The other has an 8-byte transport header with only source port, destination port, length, and checksum. Identify each protocol and list the fields you used to decide.

10. Online multiplayer games often use UDP for position updates but TCP for login and chat. Explain this mixed design.

11. A video streaming service delivers live TV using UDP, but a video-on-demand service uses TCP. Explain the trade-off each service is making.

12. TFTP (Trivial File Transfer Protocol) uses UDP, while FTP uses TCP. TFTP has its own acknowledgements and retransmission inside the application. Explain why the designers of TFTP still chose UDP.

13. TCP and UDP both use 16-bit port numbers. Explain the difference between a TCP socket and a UDP socket, and why the same port number can be used by both protocols at the same time on one machine.

### Challenge

14. A packet arrives with the RST flag set. Which transport protocol is it, and what does RST mean? Describe one common reason a host sends it.

15. A developer is designing a protocol for reading temperature sensors every second. Each reading is 4 bytes, a lost reading is acceptable because the next one arrives a second later, and low delay matters. Choose a transport protocol and justify the choice. Then explain what would change if the sensor reported a fire alarm instead.

16. QUIC is a modern transport protocol used by HTTP/3. It is built on UDP but provides reliability, ordered streams, and encryption. Explain why building on UDP is useful, and what problem this creates for older firewalls that only understand "TCP port 443 means HTTPS."

---

---

## Solutions

### Foundation — worked answers

1. Method: ask whether losing or delaying one unit of data is acceptable.
   - a. HTTPS uses TCP (port 443). A web page must arrive complete and in order; a missing piece would corrupt the page. TLS runs on top of TCP.
   - b. A single DNS lookup uses UDP (port 53). It is one small question and one small answer; the overhead of a TCP handshake would be wasteful. See [[DNS]].
   - c. SMTP uses TCP (port 25 or 587). Email must not lose or reorder any part of the message.
   - d. VoIP uses UDP (commonly with RTP). A late voice packet is useless, so retransmitting it would make the call worse. Losing one packet causes a brief glitch that listeners tolerate.
   - e. FTP uses TCP (ports 20 and 21). A file must arrive byte-for-byte correct.

2. TCP. The flags in order are SYN, SYN-ACK, ACK. This is the three-way handshake described in [[TCP-Three-Way-Handshake]].

3. TCP retransmits lost segments. UDP does not; the application is responsible if it cares. See [[TCP-Retransmission]].

4. TCP minimum header is 20 bytes (it can grow to 60 with options). UDP header is 8 bytes. TCP is larger because it must carry sequence numbers, acknowledgement numbers, a window size for flow control, and several control flags. UDP carries only four 16-bit fields.

5. TCP, using a sliding window. The receiver advertises how much data it can accept, and the sender limits its in-flight data to that window. See [[TCP-Flow-Control]].

6. Both have a checksum. In IPv4 the UDP checksum is optional and a value of zero means "not computed"; in IPv6 it is mandatory. TCP always includes a checksum. The checksum covers the header, the data, and a pseudo-header derived from IP addresses, which helps detect misdelivered packets. The specifications are linked in the References section.

### Intermediate — worked answers

7. Method: separate "unreliable" from "useless." UDP deliberately leaves reliability to the application so it can avoid handshake delay, retransmission delay, and ordering delays. It is a tool, not a defect. Two good uses: live voice or video, where a late packet is worse than a lost one, and small request/response lookups such as DNS, where a retry at the application layer is simpler than a TCP connection. UDP also supports one-to-many delivery with multicast and broadcast, which TCP cannot do.

8. DNS uses TCP when the response is too large for a single UDP datagram (traditionally over 512 bytes, or when the EDNS0 advertised UDP payload is exceeded), and during a zone transfer between DNS servers, which transfers a large database and needs reliability. The truncated flag in a UDP DNS response tells the client to retry over TCP. See [[DNS]].

9. The first packet is TCP. The 20-byte header with sequence and acknowledgement numbers is the TCP base header. The second packet is UDP. Its header is exactly four 16-bit fields: source port, destination port, length, and checksum. These sizes are fixed by RFC 793 and RFC 768.

10. Login and chat need certainty: a wrong password or a missing chat line is unacceptable, so TCP is used. Position updates are frequent, time-sensitive, and become stale within a fraction of a second, so UDP is used; if one update is lost, the next one arrives almost immediately with a newer position. Retransmitting an old position would be actively harmful.

11. Live TV using UDP accepts that a few pixels or frames may be lost during a moment of congestion, in exchange for steady low delay and the ability to use multicast. Video on demand using TCP accepts extra delay and buffering in exchange for a flawless file-like playback, because a paused buffer is less annoying than a corrupted scene.

12. TFTP is intentionally tiny, designed for booting diskless devices and for use in read-only memory. A full TCP implementation is large and complex. By using UDP and adding only a minimal stop-and-wait acknowledgement scheme in the application, TFTP keeps the code extremely small. The trade-off is poor performance on high-latency links, which is acceptable for its narrow use case. See [[UDP]].

13. A TCP socket is identified by the pair (local IP address, local port); a TCP connection is the 5-tuple (local IP, local port, remote IP, remote port, protocol). A UDP socket uses the same (IP, port) idea but has no connection state. Port numbers are scoped by protocol, so TCP port 53 and UDP port 53 on the same host are different endpoints and do not clash. The IP header's protocol field (6 for TCP, 17 for UDP) tells the receiver which stack to deliver the segment to. See [[Ports-and-Port-Numbers]] and [[TCP-and-UDP-Sockets]].

### Challenge — worked answers

14. RST means reset. It belongs to TCP and immediately tears down a connection, unlike a graceful FIN. A very common reason is that a host receives a TCP segment for a port on which no application is listening; the operating system replies with RST to say "there is no such connection." Firewalls also use RST to block a connection. On a scan this is often reported as a closed port. See [[TCP-Connection-Termination]].

15. Use UDP. Each 4-byte reading is tiny, one per second, and a lost sample is harmless because the next sample supersedes it. UDP avoids connection setup and keeps delay minimal. Change the scenario to a fire alarm and the reasoning flips: an alarm must never be silently lost, and ordering matters, so TCP (or an application that acknowledges alarms over UDP) becomes the correct choice. The general rule is that reliability belongs wherever the data matters, whether that is the transport layer or the application layer.

16. QUIC keeps the small, connectionless packet format and the flexibility of UDP, which lets it implement its own congestion control and reliability in user space and evolve faster than the operating system's TCP stack. It also supports connection migration: a connection survives a change of IP address, which TCP cannot do cleanly. The downside is that UDP port 443 looks unfamiliar to older firewalls and network monitoring tools that were built to treat TCP 443 as HTTPS, so those devices may block it or fail to inspect it. QUIC encrypts most of its header, which further reduces visibility. See [[HTTPS]] and [[TCP-vs-UDP]].

---

## References

Internal theory notes in this vault:

- [[TCP-vs-UDP]] — the direct comparison this exercise set tests.
- [[TCP]] and [[UDP]] — the two transport protocols in detail.
- [[TCP-Three-Way-Handshake]], [[TCP-Connection-Termination]], [[TCP-Flow-Control]], [[TCP-Congestion-Control]], [[TCP-Retransmission]] — TCP mechanisms used above.
- [[Ports-and-Port-Numbers]] and [[TCP-and-UDP-Sockets]] — how ports and sockets work.
- [[DNS]], [[DHCP]], [[HTTP]], [[HTTPS]] — application protocols mentioned in the questions.

Primary sources:

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 9293: Transmission Control Protocol (obsoletes RFC 793)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
