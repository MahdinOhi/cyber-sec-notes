---
title: TCP-IP Model
aliases:
  - TCP/IP Reference Model
  - Internet Protocol Suite Model
tags:
  - networking
  - network-models
  - tcp-ip
  - internet
  - fundamentals
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP-IP Model

> [!info]+ Key idea
>
> The TCP/IP model describes the protocol suite that actually runs the internet. It is usually presented as four layers, link, internet, transport, and application, and it grew from working code and practical experience rather than from a formal design committee. Its flexibility and open specification process are why it won.

## History

The TCP/IP model is the product of a research project, not a standards committee.

- 1969: ARPANET, funded by the US Defense Advanced Research Projects Agency (DARPA), connected its first nodes using packet switching (breaking data into independently forwarded blocks rather than reserving a dedicated circuit).
- 1974: Vint Cerf and Bob Kahn published a design for a common protocol that could interconnect different packet networks. The original design was a single protocol called TCP that combined both reliable delivery and internetworking functions.
- 1978: the functions were separated. TCP kept end-to-end reliability and addressing of processes, while IP (Internet Protocol) handled addressing of hosts and forwarding across networks.
- 1981: RFC 791 defined IPv4 and RFC 793 defined TCP. Both are still foundational documents today.
- 1 January 1983: ARPANET switched to TCP/IP in a coordinated cutover often called the flag day. This is widely treated as the birth of the internet.
- 1989: RFC 1122, Requirements for Internet Hosts — Communication Layers, collected and clarified host requirements for the link, internet, and transport layers. Its companion, RFC 1123, covers application and support protocols. RFC 1122 is the closest thing the model has to a formal architectural statement, and it explicitly names the four layers.

> [!note+] Standards evolve
>
> RFC 1122 has been updated many times, including for modern TCP behavior in RFC 9293. When a detail matters, check the current RFC rather than assuming the 1989 text is still the last word.

## The four layers and the protocol suite

RFC 1122 names four layers. Other documents use slightly different names, but the functions are the same.

| Layer | RFC 1122 name | Common alternative name | Protocols and devices |
|---|---|---|---|
| 4 | Application Layer | Application | HTTP, HTTPS, DNS, SMTP, FTP, SSH, DHCP, SNMP, NTP |
| 3 | Transport Layer | Transport | TCP, UDP |
| 2 | Internet Layer | Network / Internetwork | IP, ICMP, IGMP, ARP (boundary), routers |
| 1 | Link Layer | Network Interface / Network Access | Ethernet, Wi-Fi, PPP, switches, NICs |

Notice that the model does not define a separate physical layer. The link layer is responsible for dealing with the details of the connected network, including how IP datagrams are mapped to a local network frame. In practice, engineers still talk about the physical medium underneath it.

ARP deserves a note. It maps an IP address to a local hardware address, and RFC 1122 discusses it in its link layer chapter, even though it carries an IP address. Such boundary-crossing is normal in the internet suite and is one reason rigid layer diagrams should be treated as approximations. See [[ARP]] and [[MAC-Addressing]].

```mermaid
flowchart TB
    subgraph APP["Application layer"]
        A["HTTP - DNS - SMTP - FTP - SSH"]
    end
    subgraph TR["Transport layer"]
        T["TCP - UDP"]
    end
    subgraph NET["Internet layer"]
        I["IP - ICMP - IGMP - ARP at the boundary"]
    end
    subgraph LINK["Link layer"]
        L["Ethernet - Wi-Fi - PPP"]
    end
    APP -->|"message"| TR
    TR -->|"segment or datagram"| NET
    NET -->|"packet / frame"| LINK
    LINK -->|"bits on the medium"| MEDIUM["Physical medium"]
```

The arrows show the direction of encapsulation on the sending host. At the receiver the order reverses: the link layer removes its frame, IP examines the datagram, the transport layer uses the port number, and the application layer delivers the message. See [[Data-Encapsulation-and-Decapsulation]] for the complete trace.

## Four layers or five?

Both interpretations are common, and neither is wrong if you know which one is being used.

The four-layer interpretation follows RFC 1122: link, internet, transport, application. It is the historically accurate description of the internet architecture.

The five-layer teaching interpretation splits the link layer into two:

- Physical layer: bits, signaling, and media.
- Data link layer: framing, MAC addressing, and error detection.

This version is popular in textbooks because it lines up neatly with the bottom two layers of the OSI model, which makes comparison and exam questions easier. When someone says "Layer 2 switch" while discussing TCP/IP networks, they are using the five-layer teaching vocabulary borrowed from OSI.

A handful of sources describe a seven-layer TCP/IP model by further subdividing the application layer. This is rare and generally discouraged; it adds confusion without adding precision.

## The robustness principle and design philosophy

RFC 1122 records a rule that has shaped the internet: be liberal in what you accept, and conservative in what you send. Software should tolerate malformed or unexpected input as long as the meaning is clear, while being careful to produce well-formed output.

Other architectural assumptions stated in RFC 1122 include:

- The internet is a network of networks. Hosts attach to particular networks; their connection to the internet as a whole is conceptual.
- Gateways (routers) do not keep per-connection state. They forward each IP datagram independently, which allows redundant paths and fast recovery from failures.
- End-to-end reliability and flow control belong in the hosts, not in the network core.
- Routing complexity belongs in the gateways, not in the hosts.
- The system must tolerate wide variation in bandwidth, delay, loss, reordering, and packet size.

These choices explain why IP is simple and why TCP is complex. They also explain why the internet scaled so successfully: adding a new network did not require changing the core.

## Why TCP/IP became the practical model

- It was implemented and deployed first. A running, interoperable suite is more persuasive than a specification.
- It is documented in openly available RFCs, so anyone can implement it.
- It tolerates many underlying network technologies. IP runs over Ethernet, Wi-Fi, fiber, satellite links, and more.
- It degrades gracefully. If a path fails, subsequent datagrams can take another route.
- It evolved through working consensus. New protocols and options were added incrementally without redesigning the whole stack.

The OSI model is still valuable as a vocabulary and teaching tool, but the internet is built on TCP/IP. The side-by-side comparison is in [[OSI-vs-TCP-IP]], and the layer notes [[Network-Layer]], [[Transport-Layer]], and [[Application-Layer]] describe the TCP/IP layers in detail.

## Common misconceptions

- "TCP/IP is one protocol." It is a suite of many protocols; TCP and IP are the two most famous members.
- "TCP/IP has exactly four layers." Four is the RFC 1122 interpretation; five is a widely used teaching version.
- "TCP/IP has no session or presentation functions." It has no separate layers for them, but the functions still exist inside applications and TLS.
- "The model defines how packets look." The model defines categories; the RFCs define the actual formats.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), especially Sections 1.1.1 to 1.1.3 and 1.2.2
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), September 1981
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793), September 1981
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768), August 1980
- [RFC 1123: Requirements for Internet Hosts — Application and Support](https://www.rfc-editor.org/rfc/rfc1123)
