---
title: OSI vs TCP-IP
aliases:
  - OSI Model Compared with TCP/IP
  - Comparison of OSI and TCP/IP Models
tags:
  - networking
  - network-models
  - osi
  - tcp-ip
  - comparison
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# OSI vs TCP-IP

> [!info]+ Key idea
>
> OSI is a formal seven-layer reference model designed before the protocols that would use it. TCP/IP is a four-layer description of the suite that actually runs the internet. Their layers do not map one to one, mainly because TCP/IP folds the OSI session and presentation functions into its application layer.

## The two models in one paragraph each

The OSI model (ISO/IEC 7498-1, identical to ITU-T X.200) was created by standards organisations to give vendors a common structure for network systems. It is prescriptive: it defines layers, services, and interfaces in detail. Its protocol suite never achieved widespread use, but its vocabulary did. See [[OSI-Model]].

The TCP/IP model describes the internet protocol suite, which grew out of DARPA research in the 1970s and was deployed on ARPANET in 1983. It is pragmatic: it describes what working implementations actually do. RFC 1122 is its closest architectural reference. See [[TCP-IP-Model]].

## Layer-by-layer comparison

| OSI layer | TCP/IP layer (RFC 1122) | What differs |
|---|---|---|
| 7 Application | Application | OSI separates user-facing services; TCP/IP includes all upper-layer functions |
| 6 Presentation | Application | No separate layer; encoding, serialization, compression, and encryption live in application formats and TLS |
| 5 Session | Application | No separate layer; dialog and resumption handled by applications, TCP state, or TLS |
| 4 Transport | Transport | Closest match; TCP and UDP fit both descriptions |
| 3 Network | Internet | Same core job: logical addressing, forwarding, fragmentation |
| 2 Data Link | Link | TCP/IP calls it link or network interface; ARP sits at the boundary |
| 1 Physical | Link (implicit) | TCP/IP does not define a separate physical layer, but real implementations obviously need one |

```mermaid
flowchart LR
    subgraph OSI["OSI - 7 layers"]
        direction TB
        O7["7 Application"]
        O6["6 Presentation"]
        O5["5 Session"]
        O4["4 Transport"]
        O3["3 Network"]
        O2["2 Data Link"]
        O1["1 Physical"]
        O7 --> O6
        O6 --> O5
        O5 --> O4
        O4 --> O3
        O3 --> O2
        O2 --> O1
    end
    subgraph TCPIP["TCP/IP - 4 layers per RFC 1122"]
        direction TB
        T4["Application"]
        T3["Transport"]
        T2["Internet"]
        T1["Link"]
        T4 --> T3
        T3 --> T2
        T2 --> T1
    end
    O7 -.-> T4
    O6 -.-> T4
    O5 -.-> T4
    O4 -.-> T3
    O3 -.-> T2
    O2 -.-> T1
    O1 -.-> T1
```

The dotted arrows are mappings of function, not equalities. Three OSI layers (5, 6, and 7) collapse into one TCP/IP layer, and the two bottom OSI layers collapse into the TCP/IP link layer. This is why a question such as "which TCP/IP layer is a switch?" has a fuzzy answer: it is the link layer, which corresponds to OSI layers 1 and 2 depending on which part of the device you mean.

## Philosophical differences

| Aspect | OSI approach | TCP/IP approach |
|---|---|---|
| Origin | Standards committee, model designed first | Research project, code deployed first |
| Method | Prescriptive and formal | Pragmatic and descriptive |
| Goal | Interoperability between any vendors' systems | Working interconnection of real networks |
| Reliability | Defined at multiple layers, with connection-oriented and connectionless options | Connectionless IP; reliability added end to end at transport |
| Specification style | Detailed service definitions | RFCs describing protocols and host requirements |
| Outcome | Model survived; its protocols did not | Suite became the internet; its model is a simplification |

The end-to-end principle is the clearest sign of the difference. RFC 1122 states that gateways do not keep per-connection state and that end-to-end reliability and flow control belong in the hosts. OSI was more willing to place those functions inside the network at several layers. TCP/IP chose a simple network core and pushed intelligence to the edges, which made the internet easier to scale and extend.

## Session and presentation: the main disagreement

RFC 1122 says that the internet application layer "essentially combines the functions of the top two layers — Presentation and Application — of the OSI reference model." It does not mention a session layer at all, because the suite does not have one.

The reasons are practical:

- TCP already supplies an ordered, reliable byte stream with connection setup and teardown. For many applications that is enough structure.
- Turn-taking, checkpoints, and resume behaviour are easier to implement in the application that knows what the data means.
- Encryption and representation are handled by TLS and by data formats such as JSON and UTF-8.
- The OSI session protocol was complex and never widely implemented.

So the functions did not disappear; they moved. A TLS session, an HTTP cookie, and a download that resumes from a byte offset are all examples of work that a strict OSI design would have assigned to Layers 5 and 6. See [[Session-Layer]], [[Presentation-Layer]], [[Application-Layer]], and [[HTTPS]].

## Other boundary differences

- ARP resolves an IP address to a MAC address. OSI would struggle to place it; RFC 1122 discusses it in the link layer chapter, though it carries an IP address. It is best described as sitting at the link/internet boundary. See [[ARP]].
- TLS spans several functions: encryption (OSI Layer 6), session state (Layer 5), and secure delivery to an application (Layer 7). It has no single official layer.
- The physical medium is outside the four-layer TCP/IP model as usually stated, yet must exist for the link layer to work. The five-layer teaching version fixes this by splitting link into physical and data link.
- ICMP and IGMP are carried inside IP datagrams yet serve network layer control purposes. TCP/IP places them in the internet layer alongside IP. See [[ICMP]] and [[IGMP]].

> [!important]+ Strict layering is an approximation
>
> RFC 1122 warns that strict layering is an imperfect model, because protocols at different layers interact in subtle ways and implementations often share data structures across layers. Treat both models as maps, not as the territory.

## Why both are still taught

- OSI is the shared vocabulary of networking. "Layer 3 switch," "Layer 7 firewall," and "Layer 2 attack" are understood everywhere.
- Certification exams, vendor documentation, and security tools use OSI layer numbers to classify functions and devices.
- TCP/IP is what you will actually configure, capture, and troubleshoot. Learning only OSI leaves you unable to read an RFC or a packet capture.
- Comparing the two teaches an important engineering lesson: a clean model and a deployed system can diverge, and both can still be useful.
- Security work needs both. The layer vocabulary describes where an attack happens; the protocol knowledge describes how it actually works.

## Common misconceptions

- "OSI is obsolete, so skip it." Its protocols are obsolete; its vocabulary is not.
- "TCP/IP has exactly four layers." Four is the RFC 1122 interpretation; five is a common teaching variant.
- "The layers map one to one." They do not, especially at the top and bottom of the stack.
- "One model is correct and the other is wrong." They answer different questions: OSI asks how communication can be structured in general, while TCP/IP describes a specific working suite.

## References

- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), technically identical to ISO/IEC 7498-1:1994
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Sections 1.1.3 and 1.3.2
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
