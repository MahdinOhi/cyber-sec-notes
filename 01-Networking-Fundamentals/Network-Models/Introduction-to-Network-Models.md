---
title: Introduction to Network Models
aliases:
  - Why Network Models Exist
  - Layering and Interfaces in Networking
tags:
  - networking
  - network-models
  - fundamentals
  - osi
  - tcp-ip
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Network Models

> [!info]+ Key idea
>
> A network model splits the enormous task of moving data between computers into smaller, named jobs called layers. Each layer does one part of the work and passes its result to the next layer through a defined interface, which makes complex networks understandable, buildable, and troubleshootable.

## The problem: one action, thousands of details

When you open a web page, something remarkable happens. Text, images, and code travel from a machine that may be on another continent, across copper cables, fiber optics, and radio waves, through switches and routers owned by different organizations, and arrive at your browser in the right order and without errors.

If one program had to handle every detail, that program would need to know how to encode bits onto a copper wire, how to address a network card, how to find a path through the internet, how to recover from a lost packet, how to encrypt traffic, and how to display a page. Writing, debugging, and improving such a program would be almost impossible. Worse, every manufacturer would do it differently, so devices from different vendors could not talk to each other.

Network models solve this problem by dividing the work. This approach is called layering (splitting a system into stacked levels, where each level uses the level below it and serves the level above it).

> [!note]+ A model is not a protocol
>
> A model is a way of thinking and talking about a system. It does not, by itself, specify any packet format or behavior. The actual rules are protocols (agreed-upon formats and procedures), such as IP, TCP, and Ethernet. Models organize protocols; they are not protocols themselves.

## What layering buys us

Layering is used because it provides several concrete benefits:

- It reduces complexity.
  - A programmer working on a web browser does not need to understand electrical signaling. A hardware engineer designing a network card does not need to understand HTML.
- It supports modularity.
  - Each layer can be changed or replaced without rewriting the others. Wi-Fi can replace Ethernet at the lower layers while HTTP keeps working at the top.
- It enables interoperability (the ability of different vendors' equipment to work together).
  - Because each layer has a documented interface, a card from one company can work with a switch from another.
- It simplifies troubleshooting.
  - When a connection fails, you can ask "which layer is broken?" A cable fault is a Layer 1 problem; a wrong IP address is a Layer 3 problem; a refused connection is a Layer 4 problem.
- It allows parallel development.
  - Different teams can work on different layers at the same time.

The cost of layering is some overhead. Each layer adds control information, and strict separation can get in the way of performance optimizations. RFC 1122 openly notes that strict layering is an imperfect model and that functions often involve several layers at once. The benefits still outweigh the costs, which is why every real network stack is layered.

## Layers, interfaces, and protocols

Three terms appear constantly in this domain, and they are easy to mix up.

A layer is a group of related functions that provides a service to the layer above it and uses the services of the layer below it. For example, the network layer provides "deliver this data to a distant host" to the transport layer, and uses "carry this data to the next machine" from the data link layer.

An interface is the boundary between two adjacent layers. It defines what information and commands the upper layer may pass down, and what the lower layer passes back. In real operating systems this is often a set of function calls or a well-defined data structure, such as the socket interface between an application and the transport protocol.

A protocol is the set of rules that two peers (matching layers on different machines) follow when they exchange data. A protocol defines the format of the data unit, the meaning of its fields, and the expected behavior in situations such as errors or lost data.

The distinction matters. An interface is vertical (between layers on the same machine). A protocol is horizontal (between matching layers on different machines). This is the central idea behind peer communication, explored in [[Network-Layering-and-Communication-Flow]].

```text
  Host A                                   Host B
  +----------------+                       +----------------+
  | Layer N        |   protocol  --->      | Layer N        |   <- peers talk
  +----------------+                       +----------------+
         | interface                              |
         v                                       v
  | Layer N-1      |   protocol  --->      | Layer N-1      |
  +----------------+                       +----------------+
```

## Encapsulation in one paragraph

As data moves down the stack on the sender, each layer adds a small packet of control information called a header (and, at the data link layer, a trailer). The result of one layer becomes the payload (carried data) of the layer below. This is encapsulation. On the receiver, the process runs in reverse: each layer reads and removes the header that its peer added, then hands the remaining payload upward. This is decapsulation. The complete journey is traced in [[Data-Encapsulation-and-Decapsulation]], and the names of the data units at each stage are defined in [[PDUs-Protocol-Data-Units]].

## The two models you will meet

Two models dominate networking education and practice.

The OSI model (Open Systems Interconnection) is a seven-layer reference model defined by the International Organization for Standardization. It is precise and complete, and it is the standard vocabulary for describing where functions and devices belong. Its full treatment is in [[OSI-Model]].

The TCP/IP model is the model of the actual internet. It is usually described as four layers (link, internet, transport, application), though many textbooks use a five-layer teaching version that splits the link layer into physical and data link. It grew out of practical engineering rather than committee design. See [[TCP-IP-Model]].

The comparison between them, including why both are still taught, is in [[OSI-vs-TCP-IP]].

## The postal system analogy

A postal system is the classic analogy because it has the same structure: several independent jobs, each done by a different part of the system, with a standardized interface between them.

| Postal system | Network equivalent |
|---|---|
| You write a letter | An application creates data |
| You put it in an envelope and write the recipient | A header is added with addressing information |
| Local address and street identify the building | MAC address identifies the next network interface |
| City and postal code route it across the country | IP address identifies the final destination network and host |
| A sorting office reads only the outer label | A switch or router reads only the header of its own layer |
| A new transport label is added for each leg | Each link gets a fresh data link header |
| The letter carrier converts the bag into physical movement | The physical layer turns bits into electrical, optical, or radio signals |
| The recipient opens the envelope | The receiving layer removes the header and passes the contents up |

The analogy reveals three important points. First, each step only needs to understand its own label; no postal worker needs to read the letter itself. Second, addresses are hierarchical: a street address and a country code do different jobs, just as a MAC address and an IP address do. Third, the outer packaging changes at each leg of the journey, exactly as a frame is replaced by a new frame at every router.

> [!warning]+ Where the analogy breaks
>
> A postal worker does not usually inspect or rewrite the letter, while some network devices do modify headers (a router decrements a time-to-live field and recomputes a checksum). Postal delivery is also "best effort" in a human sense but far less formal than IP's explicit best-effort service. Use the analogy to learn the structure, then return to the precise definitions.

## Why this matters in cybersecurity

Security work is layer-specific. A cable tap is a physical layer problem. MAC flooding and ARP spoofing are data link concerns. IP spoofing and route manipulation are network layer problems. Port scanning and SYN floods are transport layer issues. Application attacks such as injection live at the top. Firewalls and intrusion detection systems are often described by the highest layer they can inspect. Knowing the model lets you name the problem precisely and choose the right control, as summarized in [[Network-Layering-and-Communication-Flow]].

## Where to go next

Start with [[OSI-Model]] for the full seven-layer reference model, or [[TCP-IP-Model]] for the model that the internet actually implements. Then read [[Data-Encapsulation-and-Decapsulation]] to watch a single request travel through the layers.

## References

- [ISO/IEC 7498-1:1994, Information technology — Open Systems Interconnection — Basic Reference Model: The Basic Model](https://www.itu.int/rec/T-REC-X.200/en) (ITU-T X.200 is the technically identical, freely available text)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), especially Section 1.1.3 and Section 1.3.3
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
