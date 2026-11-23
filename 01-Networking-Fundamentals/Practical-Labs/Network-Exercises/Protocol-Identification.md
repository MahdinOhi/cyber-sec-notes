---
title: Protocol Identification — Exercises
aliases:
  - Protocol Identification Exercises
  - Network Protocol Practice
  - Packet Clue Identification
tags:
  - networking
  - exercises
  - protocols
  - packet-analysis
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Protocol Identification — Exercises

> [!info]+ Key idea
>
> Identifying a protocol from a clue means combining three things: the layer it works at, the field or behaviour that identifies it, and the problem it solves. These exercises give you packet fragments, header values, and scenarios rather than names. Review [[TCP]], [[UDP]], [[ARP]], [[ICMP]], [[IP]], and [[DNS]] before starting.

## Instructions

Read each clue and name the protocol, the layer it operates at, and the specific evidence you used. The worked answers are in a separate section at the end.

1. When a clue mentions a port, give the service that normally uses it and the transport protocol.
2. When a clue mentions an EtherType or IP protocol number, decode it from the registries rather than guessing.
3. For scenario questions, describe the sequence of messages that makes the behaviour recognisable.
4. Complete Foundation, then Intermediate, then Challenge before looking at the answers.
5. If two protocols could fit, explain which clue makes one more likely and state what extra evidence would settle it.

> [!important]+ Not every protocol uses a port
>
> ARP, ICMP, and IGMP sit at or below the network layer and are carried directly in a frame or IP packet. If a clue describes a protocol with no port number, that is a hint, not an omission. See [[Ports-and-Port-Numbers]].

---

## Questions

### Foundation

1. Identify the protocol and its layer for each clue:
   - a. An IP packet whose protocol field contains the value 1.
   - b. An Ethernet frame with EtherType `0x0806`.
   - c. A transport segment with the SYN flag set.
   - d. A UDP datagram to destination port 53.
   - e. A message that begins with the words "Who has 192.168.1.1? Tell 192.168.1.10."

2. Decode these IP protocol header numbers: 1, 2, 6, 17, 47, 89.

3. Identify the service from the port and transport: TCP 22, UDP 67, UDP 123, UDP 161, TCP 443, UDP 69.

4. Which protocol produces "Time Exceeded" messages when a packet's TTL reaches zero? Which common tool depends on those messages?

5. Match each behaviour to a protocol: the DORA exchange, a three-way handshake, a broadcast request asking for a MAC address, an echo request and echo reply.

### Intermediate

6. A device has just booted, has no IP address, and sends a broadcast asking for one. A server replies with an offer. Identify the protocol, the transport, the ports, and the four steps of the exchange.

7. A router forms adjacencies with neighbours, floods link-state advertisements, uses IP protocol number 89, and sends to multicast addresses 224.0.0.5 and 224.0.0.6. Identify the protocol and explain what the two multicast addresses are for.

8. Two routers exchange path attributes and AS numbers over a reliable TCP session on port 179. Identify the protocol and state the layer at which it runs.

9. A host sends a packet to a closed UDP port on a server. The server replies with an ICMP message of type 3. Identify the protocol, the message type, and what the code field would indicate.

10. In an IPv6 network, a host learns the MAC address of its default gateway by sending a multicast Neighbour Solicitation and receiving a Neighbour Advertisement. Name the protocol that replaces ARP here and the ICMP version it uses.

11. An Ethernet frame has EtherType `0x86DD`. What is inside the frame, and how does this differ from EtherType `0x0800`?

12. You see a TCP three-way handshake to port 443, followed by a TLS ClientHello and encrypted application data. Name every protocol you can identify in this sequence and the layer each belongs to.

### Challenge

13. A capture shows Ethernet, IPv4, UDP, source port 51000, destination port 53, and a payload containing the name `www.example.com`. Identify the application protocol and explain why UDP is normally used for this traffic. What would make the same protocol use TCP instead?

14. A capture shows many ARP requests for 192.168.1.1, followed by ARP replies claiming that 192.168.1.1 is at two different MAC addresses within a few seconds. Identify what is happening and explain the security risk.

15. A router sends packets with a TTL of 1, then 2, then 3, and each time receives an ICMP Time Exceeded message from a different router. Identify the tool and explain how the TTL values reveal the path.

16. A packet has an IPv4 header with protocol number 6, a destination port of 3389, and a payload that begins a TLS handshake. Identify the application protocol and the service. Then explain what additional evidence would be needed to say that a user is actually controlling a remote desktop, rather than merely connecting to the port.

---

---

## Solutions

### Foundation — worked answers

1. Method: match each identifying field to the protocol that defines it.
   - a. ICMP (Internet Control Message Protocol), Layer 3. IP protocol number 1 is assigned to ICMP. See [[ICMP]].
   - b. ARP, Layer 2. EtherType `0x0806` identifies an ARP message inside an Ethernet frame. See [[ARP]].
   - c. TCP, Layer 4. SYN is one of the TCP control flags and starts the three-way handshake. See [[TCP]].
   - d. DNS, Layer 7, carried in UDP. Port 53 is the well-known DNS port. See [[DNS]].
   - e. ARP, Layer 2. This is the plain-language meaning of an ARP request: it asks which MAC address owns an IPv4 address.

2. IP protocol numbers: 1 = ICMP, 2 = IGMP, 6 = TCP, 17 = UDP, 47 = GRE (Generic Routing Encapsulation, a tunneling protocol), 89 = OSPF. These values are maintained by IANA; they are not port numbers. See [[IP]] and [[IGMP]].

3. Service identification:
   - TCP 22: SSH, secure remote login, also used by SFTP and SCP.
   - UDP 67: DHCP server.
   - UDP 123: NTP, Network Time Protocol.
   - UDP 161: SNMP agent, network management.
   - TCP 443: HTTPS, HTTP over TLS.
   - UDP 69: TFTP, Trivial File Transfer Protocol.
   See [[Ports-and-Port-Numbers]].

4. ICMP. A router that receives a packet whose TTL has reached zero discards it and sends an ICMP type 11 Time Exceeded message back to the source. The traceroute tool sends packets with deliberately small TTL values and uses these messages to discover each router along the path. See [[ICMP]] and [[Traceroute-and-Packet-Forwarding]].

5. DORA exchange: DHCP (Discover, Offer, Request, Acknowledge). Three-way handshake: TCP. Broadcast request for a MAC address: ARP. Echo request and echo reply: ICMP, specifically the ping application. See [[DHCP]], [[TCP-Three-Way-Handshake]], [[ARP]], and [[ICMP]].

### Intermediate — worked answers

6. DHCP (Dynamic Host Configuration Protocol), carried in UDP using source or destination port 68 for the client and port 67 for the server. The four steps of DORA are: Discover (client broadcasts to find a DHCP server), Offer (server offers an address and configuration), Request (client asks for the offered address), and Acknowledge (server confirms and the client configures the interface). A common mnemonic is discover, offer, request, acknowledge. See [[DHCP]].

7. OSPF (Open Shortest Path First), a link-state interior gateway protocol that runs directly over IP with protocol number 89. OSPF does not use TCP or UDP ports. Multicast address 224.0.0.5 means all OSPF-speaking routers on the link, and 224.0.0.6 means all designated routers and backup designated routers. On a multi-access network such as Ethernet, routers elect a designated router to reduce the number of adjacencies. See [[OSPF]].

8. BGP (Border Routing Protocol, specifically BGP version 4). It runs at Layer 7 as an application protocol and uses TCP port 179 for a reliable session between peers. BGP is the protocol that connects autonomous systems (networks under one administrative control) across the internet, and it selects paths using attributes such as AS path length. See [[BGP]].

9. ICMP. Type 3 means destination unreachable. The code field gives the reason; for a closed UDP port the code is 3, which means port unreachable. This is how a UDP client learns that nothing is listening, even though UDP itself has no error reporting. For a closed TCP port, the host usually replies with a TCP RST instead. See [[ICMP]] and [[TCP-Connection-Termination]].

10. IPv6 Neighbor Discovery (NDP), which uses ICMPv6. Neighbour Solicitation is an ICMPv6 type 135 message sent to a solicited-node multicast address, and Neighbour Advertisement is type 136. NDP replaces ARP in IPv6 and adds other functions such as router discovery and duplicate address detection. See [[IPv6-Neighbor-Discovery]].

11. EtherType `0x86DD` means the frame carries an IPv6 packet. EtherType `0x0800` means IPv4. The EtherType field is the same place in the Ethernet header; the value simply tells the receiver which network-layer protocol follows. Both are Layer 2 fields identifying a Layer 3 payload. See [[IPv4-vs-IPv6]] and [[IPv6-Addressing]].

12. TCP (Layer 4) provides the reliable connection through SYN, SYN-ACK, ACK. TLS (Layers 5 and 6, the session and presentation layers) provides the ClientHello, certificate exchange, key agreement, and encryption. HTTPS (Layer 7) is the application protocol whose request and response data is carried inside the TLS record layer. The underlying IP packet is Layer 3 and the Ethernet frame is Layer 2. See [[TCP-Three-Way-Handshake]], [[HTTPS]], and [[OSI-Model]].

### Challenge — worked answers

13. The application protocol is DNS, and the payload is a DNS query for the A record (IPv4 address) of `www.example.com`. UDP is the norm for DNS queries because a question and answer are each small, a single datagram keeps the exchange fast, and an application-level retry is simpler than setting up a TCP connection for every lookup. DNS switches to TCP when the response is larger than the UDP size limit, such as an EDNS0 response that exceeds the advertised payload size, or during a zone transfer between DNS servers, which needs reliable delivery of a large dataset. See [[DNS]].

14. This pattern is ARP spoofing, also called ARP cache poisoning. One device is sending forged ARP replies claiming that the IP address 192.168.1.1 (probably the default gateway) belongs to its own MAC address, and possibly another device is claiming it too. Other hosts update their ARP caches with the false mapping, so their traffic is sent to the attacker instead of the real gateway. The attacker can then read or modify traffic in a man-in-the-middle attack, or simply drop it to cause a denial of service. Defences include Dynamic ARP Inspection, static ARP entries for critical addresses, and network segmentation. Reproduce this only in an isolated lab. See [[ARP]].

15. The tool is traceroute (or tracert on Windows). It sends packets with TTL set to 1 first. The first router decrements the TTL to 0, discards the packet, and replies with ICMP Time Exceeded, revealing its address. The source then sends a packet with TTL 2, so the first router forwards it and the second router replies, and so on. Repeating with increasing TTL values reveals each router in order until the destination responds. On Linux, traceroute typically uses UDP probes; Windows tracert uses ICMP echo requests; either way the discovery mechanism is ICMP Time Exceeded. See [[Traceroute-and-Packet-Forwarding]] and [[ICMP]].

16. The application protocol is RDP (Remote Desktop Protocol), normally TCP port 3389, with TLS used to secure the session. Identification: IP protocol 6 means TCP, port 3389 means RDP, and a TLS handshake means the connection is being encrypted. What you cannot conclude from this alone is that a user is actively controlling the desktop. The connection could be a health check, a scanner, an automated tool, or a failed login attempt. Stronger evidence would include successful authentication events in Windows Event Logs, ongoing bidirectional activity with interactive patterns such as mouse and keyboard traffic, the duration of the session, and correlation with a known user account. Packet metadata identifies the service; host logs identify the user. See [[Ports-and-Port-Numbers]] and [[HTTPS]] for the TLS comparison.

---

## References

Internal theory notes in this vault:

- [[TCP]], [[UDP]], [[IP]], [[ICMP]], [[ARP]], [[IGMP]] — protocols identified in the Foundation section.
- [[DNS]], [[DHCP]], [[HTTP]], [[HTTPS]], [[BGP]], [[OSPF]] — application and routing protocols used in the clues.
- [[Ports-and-Port-Numbers]] — port and protocol number assignments.
- [[Traceroute-and-Packet-Forwarding]], [[IPv6-Neighbor-Discovery]], [[OSI-Model]] — mechanisms used in the worked answers.

Primary sources:

- [IANA Protocol Numbers registry](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
