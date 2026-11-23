---
title: Network Characteristics and Components
aliases:
  - Network Characteristics
  - Physical and Logical Components
tags:
  - networking
  - fundamentals
  - components
  - performance
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Characteristics and Components

> [!info]+ Key idea
>
> Every network can be described by a handful of measurable characteristics — bandwidth, latency, reliability, scalability, and security — and built from a set of physical and logical components. The components interact so that a weakness in one part affects the qualities of the whole.

[[What-Is-a-Computer-Network]] defined a network as nodes, links, and protocols. This note expands that picture in two directions: how we judge a network (its characteristics) and what it is made of (its components). The detailed mathematics of speed and delay lives in [[Bandwidth-Throughput-Latency-and-Jitter]].

## Performance characteristics

These are the qualities engineers measure when they design, buy, or troubleshoot a network.

### Bandwidth

Bandwidth is the maximum rate at which a link can carry data, measured in bits per second (bit/s). A 1-gigabit-per-second (1 Gbit/s) Ethernet link has a bandwidth of one billion bits per second. Think of bandwidth as the width of a highway: more lanes allow more cars through at once. Bandwidth is a capacity limit, not a guarantee of achieved speed. The speed you actually get is throughput, a distinction explained in [[Bandwidth-Throughput-Latency-and-Jitter]].

### Latency

Latency is the time it takes for one bit or one packet to travel from source to destination. It is usually measured in milliseconds (ms). Latency comes from several sources: the time to push bits onto the link, the time signals spend traveling along the medium (propagation delay), the time devices spend processing and forwarding, and any queuing delay when links are busy. Latency matters enormously for interactive applications such as voice calls and online games, where slow response feels worse than slow download.

### Reliability

Reliability is the ability of a network to deliver data correctly and consistently over time. It is expressed as uptime percentages (for example, 99.9 percent availability), error rates, or mean time between failures. A reliable network uses redundant links and devices, error detection, and quick recovery mechanisms. Reliability is both a design property and an operational one.

### Scalability

Scalability is the ability of a network to grow — more users, more devices, more traffic — without a collapse in performance or a complete redesign. A scalable network uses hierarchy and modular design, which you will see in [[Network-Architectures]]. Poorly scaled networks develop bottlenecks and become hard to secure as they grow.

### Security

Security is the ability of a network to protect the confidentiality, integrity, and availability of its data and resources. It is not a single device but a property that emerges from every component: strong protocols, correctly configured devices, segmentation, monitoring, and access control. Security is discussed in every device note in this module because each device can be both a defense point and a target.

> [!note]+ The characteristics trade off against one another
>
> Adding redundancy improves reliability but raises cost and complexity. Adding encryption improves security but can increase latency. A designer balances these qualities for the purpose of the network. There is no single "best" network, only a network well suited to its job.

## Physical components

Physical components are the tangible things you can see, hold, or measure.

Nodes are the devices that send, receive, or forward data. End devices (also called hosts) are the endpoints of communication: computers, phones, printers, servers, and cameras. Intermediate devices move data between hosts: switches, routers, and access points. Each has a specific role described in [[Network-Devices]].

Network interface cards (NICs) are the hardware that connects a node to a network. A NIC handles the physical signaling and the hardware addressing (MAC address) for the link. Every device that joins a network needs one, whether it is a physical card or a virtual interface in a virtual machine.

Transmission media are the paths that carry the signal. Guided media include copper twisted-pair cable (common Ethernet cable) and optical fiber (glass or plastic strands that carry light). Unguided media carry signals through the air as radio waves, as in Wi-Fi, cellular, and satellite links. The medium determines distance limits, bandwidth, and susceptibility to interference.

Network devices are the intermediate hardware. A repeater or hub works at the physical layer, a switch or bridge at the data-link layer, and a router at the network layer. The overview in [[Network-Devices]] compares them all, and each has its own note.

## Logical components

Logical components are the rules, addresses, and software structures that give meaning to the physical parts.

Protocols are the agreed rules for communication. They define message formats, addressing, error handling, and the order in which steps occur. Examples include Ethernet for local links, IP (Internet Protocol) for logical addressing, TCP (Transmission Control Protocol) for reliable delivery, and HTTP (Hypertext Transfer Protocol) for web requests. The layered model that organizes them is [[OSI-Model]].

Addresses identify where data comes from and where it goes. MAC addresses identify interfaces on a local link; IP addresses identify devices across networks; port numbers identify applications within a device. Each address type belongs to a different layer.

Services and applications are the software that uses the network. A service is a program that offers some capability to other devices — a web server serving pages, a DNS server resolving names, or a DHCP server handing out addresses. Clients are the programs that request those services.

> [!important]+ Physical versus logical
>
> A cable (physical) carries bits, but a protocol (logical) decides what those bits mean. You can replace a copper link with a fiber link without changing the IP addresses or applications, because the logical layer stays the same. This separation is the reason layered models work.

## How the components interact

The parts work together as a chain. An application creates data and hands it to the transport layer, which wraps it with delivery information. The network layer adds source and destination IP addresses. The data-link layer adds MAC addresses for the next local hop. The NIC converts the resulting bits into electrical, optical, or radio signals, and the medium carries them to the next device. At each hop an intermediate device reads only as much of the wrapping as its job requires, then forwards the data onward. At the destination, the process unwinds in reverse.

```mermaid
flowchart LR
    APP["Application<br/>(service or client)"] --> PROTO["Protocols and addresses<br/>(logical rules)"]
    NIC["NIC and media<br/>(physical signaling)"] --> DEV["Intermediate devices<br/>(switch / router)"]
    PROTO --> NIC
    DEV --> NIC2["Receiving NIC"]
    NIC2 --> RAPP["Receiving application"]
```

This simplified flow shows why a failure anywhere in the chain breaks communication. A damaged cable (physical) cannot carry bits, a wrong IP address (logical) sends data to the wrong destination, and a misconfigured device forwards traffic into a dead end. Troubleshooting is the practice of walking this chain and checking each link.

Security follows the same chain. An attacker can exploit a vulnerable application, spoof an address, abuse a protocol, or tamper with a device. A defender who understands how the components interact knows where to place controls and where to look for evidence.

## Where this leads

Next you will classify networks by size and purpose in [[Types-of-Networks]], then study their physical layouts in [[Network-Topologies]]. For a precise treatment of bandwidth, throughput, latency, and jitter, continue to [[Bandwidth-Throughput-Latency-and-Jitter]].

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
