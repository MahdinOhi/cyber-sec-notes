---
title: TCP and UDP Connections in Netcat
aliases:
  - Netcat TCP and UDP
  - Socket States with Netcat
tags:
  - netcat
  - tcp
  - udp
  - sockets
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP and UDP Connections in Netcat

> [!info]+ Key idea
>
> Netcat's behaviour is defined by the transport protocol underneath it. TCP gives a reliable byte stream with a handshake and finite connection states, while UDP sends independent datagrams with no handshake. Understanding these states explains what Netcat reports and why UDP results are ambiguous.

## Introduction and purpose

When Netcat opens a connection, the kernel performs protocol work on its behalf. The tool's output reflects that work: a connected session, a refused connection, a timeout, or a silent datagram. A tester who understands the underlying states can interpret these messages correctly instead of guessing.

This note explains TCP connection establishment and teardown, the states a socket passes through, and how Netcat's client and listener modes map onto them. It then contrasts UDP and shows what changes when `-u` is used. Authoritative protocol background is in `01-Networking-Fundamentals/Protocols/`; this note covers only what is needed to use Netcat.

## TCP connection establishment

TCP is a connection-oriented transport defined in RFC 793. Before any application data flows, the two ends synchronise through the three-way handshake.

1. The client sends a SYN segment with an initial sequence number.
2. The server replies with SYN-ACK, acknowledging the client's number and providing its own.
3. The client sends ACK, completing the handshake.

At this point the socket is in the ESTABLISHED state and both sides may send data. Netcat's client mode triggers this sequence when it calls `connect()`. Its listener mode calls `listen()` to enter the LISTEN state and `accept()` to complete a handshake when a client arrives.

```text
client                         server
  |--- SYN -------------------->|
  |<-- SYN-ACK -----------------|   LISTEN to SYN-RECEIVED
  |--- ACK -------------------->|   ESTABLISHED on both sides
```

If no process listens on the target port, the target kernel replies with RST and Netcat reports a refused connection. If a firewall drops the SYN, Netcat waits until its `-w` timeout expires. These two outcomes are different: refused means the host answered; silence means something dropped the packet or the host is unreachable.

## TCP states relevant to Netcat

A TCP connection moves through a finite set of states. The ones a Netcat user encounters most often are:

- LISTEN: a socket is waiting for incoming connections. Netcat's `-l` puts it here.
- SYN-SENT: a SYN has been sent and the client is waiting for SYN-ACK.
- SYN-RECEIVED: a server has received SYN and sent SYN-ACK.
- ESTABLISHED: data can flow in both directions. This is the normal connected session.
- FIN-WAIT-1 and FIN-WAIT-2: the local side has sent FIN and is waiting for acknowledgement.
- CLOSE-WAIT: the remote side has closed and the local application has not yet closed.
- LAST-ACK, TIME-WAIT, and CLOSED: the final stages of teardown.

A graceful close uses FIN segments; an abrupt close uses RST. When you press Ctrl-C on a Netcat session, the program usually sends FIN. If the process is killed, the kernel may send RST. A service that logs connections will record the difference.

TIME-WAIT exists so that delayed packets from a closed connection cannot confuse a new one with the same addresses and ports. It can keep a port occupied briefly after Netcat exits, which occasionally matters when restarting a listener quickly.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: bind and listen
    CLOSED --> SYN_SENT: connect sends SYN
    SYN_SENT --> ESTABLISHED: receive SYN-ACK
    LISTEN --> SYN_RECEIVED: receive SYN
    SYN_RECEIVED --> ESTABLISHED: send SYN-ACK
    ESTABLISHED --> FIN_WAIT_1: local close
    FIN_WAIT_1 --> TIME_WAIT: FIN exchanged
    TIME_WAIT --> CLOSED: timer expires
    ESTABLISHED --> CLOSE_WAIT: remote close
```

The diagram shows the normal path. `SYN_SENT` is written with an underscore because Mermaid state names do not accept hyphens; this is a diagram convention, not a protocol name change.

## Observing states in the lab

Linux exposes live socket states through `ss`. With a listener running in one terminal:

```bash
nc -lvnp 4444
```

In another terminal, check the listening socket:

```bash
ss -ltnp | grep 4444
```

The `-l` flag shows listening sockets, `-t` TCP, `-n` numeric addresses, and `-p` the owning process. The state column reads LISTEN.

Connect from the same host:

```bash
nc -nv 127.0.0.1 4444
```

Check again:

```bash
ss -tnp | grep 4444
```

Established connections appear with state ESTABLISHED. After typing text and pressing Ctrl-D on the client, the connection moves through FIN-WAIT and TIME-WAIT before disappearing. This is a direct observation of the states described above, and it stays entirely on the local lab machine.

## UDP behaviour

UDP is defined in RFC 768 and is connectionless. Netcat's `-u` sends datagrams without a handshake. There is no LISTEN-to-ESTABLISHED transition, no sequence numbers, and no automatic retransmission.

In client mode, `nc -u host port` sends whatever you type as datagrams. The remote end may receive them or not, and Netcat has no way to know unless a reply arrives. In listener mode, `nc -ul port` waits for a datagram and replies to the source of the first one.

A consequence is that UDP "connection" results are ambiguous. A zero-I/O UDP check with `nc -uvz` may report success simply because no ICMP error came back. A closed UDP port normally generates an ICMP port-unreachable message from RFC 792, but firewalls often suppress it, so both open and filtered ports look the same.

```bash
nc -ulvnp 5555
```

Purpose: a local UDP listener on port 5555 for a lab experiment. Send to it from another terminal:

```bash
nc -uv 127.0.0.1 5555
```

Type a line and press Enter. Each line is a datagram. Stop both processes with Ctrl-C and verify they exited.

## Security analysis and authorized use

TCP state behaviour matters defensively. A listener in LISTEN is visible to a port scan; an established connection is logged by the application; a half-open scan may not be. A defender reading `ss` output can see which processes hold sockets and which states are unusually numerous, such as a flood of SYN-RECEIVED entries.

UDP is harder to defend because it is easy to spoof and easy to flood. A UDP listener that replies to the first source can be misused for amplification in principle, which is another reason to keep lab listeners isolated.

> [!warning]+ Authorized use only
>
> Run listener and connection experiments only on local VMs, loopback, or private lab ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16. Never connect to public services to test states, never leave a listener running on a shared machine, and use dummy credentials and synthetic data.

> [!important+] Connection success is not service health
>
> An ESTABLISHED TCP session means the handshake completed, not that the application worked. A UDP datagram sent is not proof it arrived. Verify at the application layer where possible.

## Advanced: half-open connections and detection

A tester can observe half-open behaviour by sending a SYN without completing the handshake, which Nmap does in SYN scans. Netcat itself always completes the handshake in normal client mode, so it is not a half-open tool. Understanding the distinction explains why Netcat connections appear in application logs while SYN scans may not.

Detection engineering uses connection states as signals. A large number of SYN-RECEIVED entries on a server is a classic indicator of a SYN flood. A defender can practise observing this in a lab by generating traffic from a second lab VM and reading `ss` output, then applying a firewall or kernel tuning change and observing the difference.

Integration with packet analysis is useful. Capture the handshake with tcpdump while running the Netcat example and open the capture in Wireshark. The sequence of SYN, SYN-ACK, and ACK matches the state transitions exactly. See `05-Linux-and-Ethical-Hacking-Tools/Network-Analysis-Tools/` for the analysis tools.

## Common mistakes and misconceptions

Believing that a TCP connection proves an application is healthy is wrong. Believing that UDP reports open ports reliably is wrong. Confusing a refused connection with a filtered one is common; the first is an answer, the second is silence. Forgetting that TIME-WAIT briefly holds a port can confuse a quick listener restart. Assuming Mermaid state labels use hyphens is a diagram issue: the note uses SYN_SENT for rendering only.

## Summary

Netcat inherits TCP's handshake and state machine: LISTEN, SYN-SENT, ESTABLISHED, FIN-WAIT, TIME-WAIT, and CLOSED. A successful `connect()` means the handshake completed, while RST means refusal and silence means a drop. UDP has no handshake, so results are ambiguous. `ss` makes the states observable on a local lab machine, and tcpdump shows the matching packets. All experiments must stay on local or private lab hosts with cleanup and detection. Continue with [[Client-Mode]].

## Observing teardown in detail

Connection teardown is as instructive as setup. A graceful TCP close uses a four-way exchange of FIN and ACK segments. The side that closes first moves through FIN-WAIT-1 and FIN-WAIT-2, then TIME-WAIT. The other side moves through CLOSE-WAIT and LAST-ACK before reaching CLOSED. TIME-WAIT lasts long enough to let delayed packets from the old connection expire, which prevents them from being mistaken for part of a new connection with the same addresses and ports.

With a Netcat listener running, open a connection from a second terminal and close the client with Ctrl-D rather than Ctrl-C. Watch `ss -tnp` during and after the close. Ctrl-D sends EOF on standard input, which leads Netcat to close its writing side gracefully. Ctrl-C terminates the process and may produce an RST instead. The difference is visible in the sequence of states and in a packet capture.

This distinction matters in logs. An application that records a clean close can infer that the client finished its request. A reset may indicate an interruption or an error. A tester who understands the difference can describe accurately what happened.

## Sequence numbers and reliability

TCP assigns a sequence number to each byte sent and expects an acknowledgement for data received. This is how the protocol provides reliable, ordered delivery. Netcat hides the mechanism because it hands the application a simple byte stream, but a packet capture reveals the sequence and acknowledgement numbers advancing as data flows.

Retransmission happens when an acknowledgement does not arrive in time. On a healthy local network this is rare. A tester who sees many retransmissions in a capture should suspect congestion, a firewall, or a failing link, because those conditions can distort a banner read or file transfer. The observation belongs in the limitations of the lab report.

Flow control uses a receive window advertised by each side. If the receiver is slow, the window shrinks and the sender pauses. This is why a large file transfer to a constrained lab VM may slow down rather than fail. [[Timeouts]] in the Gobuster series covers a related issue from the tool's perspective.

## UDP specifics and datagram boundaries

UDP has no sequence numbers, acknowledgements, or retransmission. Each `send` produces a datagram that may arrive, arrive out of order, arrive twice, or not arrive. Netcat's `-u` maps each line typed into a separate datagram in many implementations, which is why pressing Enter sends a unit of data.

A UDP listener in Netcat typically replies to the first source that sends a datagram. There is no accept step and no per-client state in the same sense as TCP. A second sender may be ignored or may displace the first depending on the implementation. This behaviour is a reason to keep UDP experiments to one client at a time in the lab.

ICMP port-unreachable messages are how a UDP sender learns that no service listens on a port. RFC 792 defines these messages. A firewall may suppress them, so silence is ambiguous. A zero-I/O UDP check with `nc -uvz` can therefore report a false success. Verify UDP reachability with a protocol-specific client such as `dig` for DNS or `snmpget` for SNMP.

## State table reference

The table summarises states a Netcat user may see and what they mean.

| State | Meaning in the lab |
|---|---|
| LISTEN | A Netcat listener is waiting on a port |
| SYN-SENT | A client has sent SYN and waits for SYN-ACK |
| ESTABLISHED | Data can flow in both directions |
| FIN-WAIT-1 | Local side has sent FIN and waits for ACK |
| FIN-WAIT-2 | FIN acknowledged, waiting for remote FIN |
| TIME-WAIT | Closing side waits before releasing the port |
| CLOSE-WAIT | Remote side closed, local application has not |
| LAST-ACK | Local side has sent its final ACK |
| CLOSED | No connection |

Read the table as a map of what `ss` reports. It does not include less common states such as CLOSING, which appears when both sides close simultaneously.

## Extended detection view

TCP states are a detection source. A server with many SYN-RECEIVED entries may be experiencing a SYN flood. A host with an unexpected listener in LISTEN may have an unauthorised service. A client with many connections in TIME-WAIT may have been scanning. A defender can script periodic `ss` sampling and compare counts against a baseline.

In the lab, generate a small number of connections with Netcat and watch the counts change. Then run a faster port check from a second VM and observe the difference. This gives concrete experience with the telemetry that a detection rule would consume.

## Advanced experiments

Capture the handshake and teardown with tcpdump while running the loopback example:

```bash
sudo tcpdump -i lo -nn -w nc_states.pcap tcp port 4444
```

Open the capture in Wireshark and follow the TCP stream. The flags on each segment correspond to the states observed with `ss`. This is the clearest way to connect the abstract state model to real packets.

Repeat with UDP and observe that there is no handshake, only datagrams and perhaps an ICMP reply. The contrast makes the difference between the transports concrete.

## Common mistakes extended

Believing a TCP connection proves application health is wrong. Treating UDP silence as success is wrong. Confusing refusal with timeout leads to wrong conclusions. Forgetting TIME-WAIT can cause confusion when restarting a listener. Assuming Mermaid underscores are protocol names is wrong; they are a rendering convention. Using a UDP zero-I/O result as proof of an open service is unreliable.

## Final checklist for a transport exercise

Confirm the target is loopback or a private lab host, identify the implementation, set a timeout, choose TCP or UDP deliberately, observe the state with `ss`, and capture the packets with tcpdump where useful. Stop both ends after the session and confirm no socket remains.

Record the implementation, commands, states observed, and capture file name. A UDP exercise should note the ambiguity explicitly; a TCP exercise should note whether the close was graceful or a reset. These details turn a simple connection into a reproducible observation.

## The transferable idea

Netcat does not create the transport behaviour; the kernel does. Understanding the handshake, the states, and the difference between stream and datagram service is knowledge that applies to every network tool, not only this one. This note uses Netcat as a window into that behaviour. Authoritative background belongs in `01-Networking-Fundamentals/Protocols/`, and packet-level analysis in `05-Linux-and-Ethical-Hacking-Tools/Network-Analysis-Tools/`.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF, 1980. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
