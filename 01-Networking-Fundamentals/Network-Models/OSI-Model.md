---
title: OSI Model
aliases:
  - Open Systems Interconnection Model
  - Seven-Layer OSI Reference Model
tags:
  - networking
  - network-models
  - osi
  - reference-model
  - fundamentals
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# OSI Model

> [!info]+ Key idea
>
> The OSI model is a seven-layer reference model that divides network communication into application, presentation, session, transport, network, data link, and physical layers. It is not a protocol or a product; it is a shared vocabulary that describes which job each part of a network performs and how the parts fit together.

## History and origin

In the 1970s, computer networks were growing rapidly, but different vendors built incompatible systems. A machine from one manufacturer often could not communicate with one from another. The International Organization for Standardization (ISO, an international body that develops standards) began work on a general reference model so that future systems could be designed against a common structure.

The result was the Open Systems Interconnection (OSI) Basic Reference Model. The first version was published in 1984 as ISO 7498; the current version is ISO/IEC 7498-1:1994. The text is technically identical to ITU-T Recommendation X.200 (07/1994), which is freely available and is the source most readers can actually consult. The model describes seven layers, numbered from 1 at the bottom to 7 at the top.

> [!note]+ Model versus implementation
>
> ISO also developed a family of OSI protocols (such as CLNP for networking and TP4 for transport). Those protocols are historical and lost the marketplace to TCP/IP. When people say "the OSI model" today, they mean the reference model, not the protocol suite.

## The seven layers at a glance

| Number | Layer | Main job | Typical examples | PDU name |
|---|---|---|---|---|
| 7 | Application | Provide network services to user programs | HTTP, DNS, SMTP, FTP | Data |
| 6 | Presentation | Translate, encode, compress, and encrypt data | ASCII, UTF-8, ASN.1, TLS | Data |
| 5 | Session | Manage dialogs, checkpoints, and synchronization | RPC, NetBIOS, TLS session state | Data |
| 4 | Transport | End-to-end delivery between processes | TCP, UDP | Segment or datagram |
| 3 | Network | Logical addressing, routing, fragmentation | IP, ICMP, IGMP | Packet or datagram |
| 2 | Data Link | Framing, MAC addressing, error detection | Ethernet, Wi-Fi, PPP | Frame |
| 1 | Physical | Bits, signaling, and transmission media | Copper, fiber, radio | Bits |

The bottom three layers are often called the media layers (or lower layers) because they deal with moving data across a physical path. The top three are called host layers because they run in the end systems. Layer 4 sits between the two groups and connects the network-focused lower half to the application-focused upper half.

## Peer communication and the flow of data

The most important idea in the model is peer communication. A layer on one machine behaves as though it is talking directly to the same layer on the other machine: HTTP talks to HTTP, TCP talks to TCP, IP talks to IP. This is a virtual conversation. The two peer layers never exchange data directly except at the physical layer, where actual electrical, optical, or radio signals cross the medium.

The real path is vertical. On the sender, data travels down through every layer; on the receiver, it travels back up. Each sending layer adds control information in a header, and each receiving layer reads and removes the header added by its peer.

```mermaid
flowchart TB
    subgraph A["Sender - Host A"]
        direction TB
        A7["7 Application"]
        A6["6 Presentation"]
        A5["5 Session"]
        A4["4 Transport"]
        A3["3 Network"]
        A2["2 Data Link"]
        A1["1 Physical"]
        A7 --> A6
        A6 --> A5
        A5 --> A4
        A4 --> A3
        A3 --> A2
        A2 --> A1
    end
    subgraph B["Receiver - Host B"]
        direction TB
        B1["1 Physical"]
        B2["2 Data Link"]
        B3["3 Network"]
        B4["4 Transport"]
        B5["5 Session"]
        B6["6 Presentation"]
        B7["7 Application"]
        B1 --> B2
        B2 --> B3
        B3 --> B4
        B4 --> B5
        B5 --> B6
        B6 --> B7
    end
    A1 -->|"bits on the medium"| B1
    A7 -.->|"application peer"| B7
    A6 -.->|"presentation peer"| B6
    A5 -.->|"session peer"| B5
    A4 -.->|"transport peer"| B4
    A3 -.->|"network peer"| B3
    A2 -.->|"data link peer"| B2
```

Solid arrows show the real flow inside each host and across the medium. Dotted arrows show the peer relationship that each layer believes it has with its counterpart. For example, the transport layer on Host A puts a destination port number in its header; the transport layer on Host B reads that number to decide which application should receive the data. The two transport layers never touch, but the header creates the illusion of a direct conversation. The full mechanism is examined in [[Network-Layering-and-Communication-Flow]].

## Layer 7: Application

The application layer is the point where network services meet user programs. It does not mean the browser or mail client itself; it means the standardized service that such programs use, such as HTTP for web resources, DNS for name resolution, SMTP for mail delivery, and FTP for file transfer. A browser is the user application that sits above the model and calls on these services. See [[Application-Layer]] and the protocol notes [[HTTP]], [[DNS]], [[SMTP]], and [[FTP]].

## Layer 6: Presentation

The presentation layer is concerned with the form of the data rather than its destination. It translates between the representation used by an application and a common form suitable for transmission. Tasks assigned to this layer include character encoding (ASCII and Unicode), serialization (converting structured data into a byte stream), compression, and encryption. In the real internet, these jobs are spread across application formats and TLS rather than living in a separate layer. See [[Presentation-Layer]] and [[HTTPS]].

## Layer 5: Session

The session layer manages the dialogue between two communicating applications. Its classic functions are dialog control (deciding whose turn it is to transmit), token management (handing a temporary permission back and forth), and synchronization (inserting checkpoints so a long transfer can resume after a failure instead of restarting). TCP/IP has no separate session layer; these functions are handled by applications, by the transport connection, or by TLS session state. See [[Session-Layer]].

## Layer 4: Transport

The transport layer provides end-to-end delivery between processes running on the two hosts. It breaks large application data into segments, numbers them so they can be reassembled in order, and may provide reliability through acknowledgements and retransmission. It also uses port numbers to distinguish multiple applications on the same host. TCP is the reliable, connection-oriented option; UDP is the lightweight, connectionless option. Flow control protects a slow receiver, and congestion control protects the network. See [[Transport-Layer]], [[TCP]], [[UDP]], and [[TCP-vs-UDP]].

## Layer 3: Network

The network layer moves data between different networks. It assigns logical addresses (IP addresses) that identify a host independent of the physical network it is attached to, decides which path a datagram should take (routing), and fragments a datagram when the next network cannot carry it whole. Routers operate here. IP is connectionless and makes no guarantee of delivery. See [[Network-Layer]], [[IP]], [[Routing-Fundamentals]], and [[Router]].

## Layer 2: Data Link

The data link layer prepares data for a single physical link. It packages the network layer's packet into a frame with a header and a trailer, uses MAC addresses (hardware addresses) to identify the next device on the same link, detects corrupted frames with a frame check sequence, and controls access to the shared medium. Switches and bridges operate here, learning which MAC address is reachable through each port. See [[Data-Link-Layer]], [[Switch]], [[Bridge]], and [[MAC-Addressing]].

## Layer 1: Physical

The physical layer turns bits into signals and signals back into bits. It defines voltages, light pulses, or radio waveforms, connectors, pin layouts, cable types, and data rates. It has no concept of addresses or messages; it only moves symbols across a medium. Hubs and repeaters work here, as do network interface cards. See [[Physical-Layer]], [[Hub]], and [[Repeater]].

## Encapsulation and PDUs

Each layer wraps the data it receives from the layer above with its own control information. The unit of data at a layer is called a protocol data unit (PDU). The name changes with the layer: data at the top three, segment or datagram at transport, packet or datagram at network, frame at data link, and bits at physical. A receiving layer removes its peer's header and passes the remainder, called a service data unit, upward. Both processes are described fully in [[Data-Encapsulation-and-Decapsulation]] and [[PDUs-Protocol-Data-Units]].

## Advantages of the model

- It provides a common language. An engineer in any country knows what "Layer 3 device" means.
- It separates concerns, so a change in one layer rarely forces changes in the others.
- It supports multi-vendor interoperability by defining clear interfaces between layers.
- It gives a systematic method for troubleshooting: test each layer in turn.
- It guides security design, because controls and attacks can be classified by layer.

## Criticisms and limitations

- The OSI protocol suite itself was a commercial failure. TCP/IP became the internet's standard, so the model is often described as "a great model that lost the protocol war."
- Layers 5 and 6 are thin in practice. TCP/IP has no dedicated session or presentation layer, and RFC 1122 states that its application layer essentially combines those two OSI layers.
- Functions are duplicated. Error detection and recovery can appear at several layers, which adds overhead.
- Real protocols do not always fit one layer. ARP sits at the boundary between layers 2 and 3, TLS spans transport and application concerns, and MPLS is jokingly called "Layer 2.5."
- Strict layering can hurt performance. RFC 1122 explicitly warns that strict layering is an imperfect model and that implementations often share data structures across layers.
- The model can mislead beginners into thinking the internet is built exactly in seven independent boxes. It is a lens for understanding, not a blueprint of every implementation.

> [!tip]+ Why it is still worth learning
>
> Firewalls, IDS/IPS rules, Cisco documentation, job interviews, and certification exams all use layer numbers. Even when the boundaries are fuzzy, the vocabulary is the fastest way to say exactly where a problem or an attack lives.

## OSI model in security practice

Security professionals map threats and defenses to layers. Cable tapping and jamming are physical concerns. MAC flooding, ARP spoofing, and VLAN hopping are data link concerns. IP spoofing, route manipulation, and fragmentation abuse are network concerns. Port scanning, session hijacking, and SYN floods are transport concerns. Application attacks live at Layer 7. This mapping supports defense in depth: each layer can provide an independent checkpoint, so a failure at one layer does not expose everything. The two-host walkthrough in [[Network-Layering-and-Communication-Flow]] shows those checkpoints in context. The comparison with the implementation model is in [[OSI-vs-TCP-IP]].

## References

- [ITU-T Recommendation X.200 (07/1994): Information technology — Open Systems Interconnection — Basic Reference Model: The Basic Model](https://www.itu.int/rec/T-REC-X.200/en), technically identical to ISO/IEC 7498-1:1994
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), especially Sections 1.1.3 and 1.3.3 on layering and terminology
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for observing each layer in captured traffic
