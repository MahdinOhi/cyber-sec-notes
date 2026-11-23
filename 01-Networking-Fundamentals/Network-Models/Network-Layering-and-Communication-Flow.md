---
title: Network Layering and Communication Flow
aliases:
  - How Layers Communicate
  - Peer-to-Peer Communication Flow
tags:
  - networking
  - network-models
  - communication-flow
  - security
  - fundamentals
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Layering and Communication Flow

> [!info]+ Key idea
>
> Each layer appears to talk directly to the same layer on another host, but the real path runs down one host, across the medium, and up the other. Headers create that peer-to-peer illusion, addresses change meaning at each layer, and every layer offers a separate place to defend or to fail.

## The peer-to-peer illusion

When a TCP implementation on Host A sends a segment, it behaves as though it is speaking to the TCP implementation on Host B. When IP on Host A forwards a datagram, it behaves as though it is speaking to IP on Host B. These are peer relationships: matching layers on different machines use the same protocol and exchange the same kind of unit.

The illusion is useful because it lets each layer solve one problem without knowing how the others work. The transport layer does not need to know whether the path uses fiber or Wi-Fi. The data link layer does not need to know what the HTTP request says.

The reality is different. Only the physical layers are directly connected. Every other pair of peers communicates by pushing data down through the layers on the sender, across the medium, and up through the layers on the receiver. RFC 1122 makes the same point when it notes that gateways forward datagrams independently and that end-to-end state belongs in the hosts.

```text
What peers believe:              What actually happens:
  App A  <--- HTTP --->  App B      App A -> TCP -> IP -> Eth -> bits
  TCP A  <--- TCP  --->  TCP B                                 |
  IP A   <--- IP   --->  IP B      App B <- TCP <- IP <- Eth <- bits
  Eth A  <--- Eth  --->  Eth B
```

## How a layer talks to its peer

A peer conversation happens through the header. The sending layer writes control information into it; the receiving layer reads that information and acts on it. The header is a message from one peer to another that travels inside every PDU.

Examples of peer-to-peer header information:

- The data link header carries source and destination MAC addresses, so the receiving data link layer knows whether the frame is for this device.
- The IP header carries source and destination IP addresses, a time-to-live value, and a protocol number, so the receiving network layer knows where the datagram belongs and what to do with its payload.
- The TCP header carries port numbers, sequence numbers, acknowledgment numbers, and flags, so the receiving transport layer can deliver bytes to the right process and reconstruct the stream.
- An HTTP request line and header fields tell the receiving application which resource is wanted and how the client is configured.

Notice the pattern: the same layer writes and reads the same fields. That symmetry is what makes peer communication possible. The headers are stripped off on the way up, so the receiving application sees the same original data that the sending application produced. See [[Data-Encapsulation-and-Decapsulation]] and [[PDUs-Protocol-Data-Units]].

> [!note]+ Addresses at Layer 2 are local
>
> On the first hop, the data link peer of Host A is not the final server; it is the default gateway router's LAN interface. When the router forwards the datagram, a new data link conversation begins with the next device. This is why MAC addresses change at every router while IP addresses do not.

## Addressing at each layer

| Layer | Identifier used | Scope | Example from the web-request walkthrough |
|---|---|---|---|
| Application | Service names, URIs, resource identifiers | Application-specific | `http://example.com/index.html`, a mailbox name |
| Presentation | Encoding and format identifiers, if any | End to end | UTF-8, JSON, TLS cipher suite |
| Session | Session and call identifiers in real systems | Conversation | TLS ticket, RPC call number |
| Transport | Source and destination port numbers | Within a host | Source 49152, destination 80 |
| Network | Source and destination IP addresses | End to end across networks | 192.168.1.10 to 203.0.113.10 |
| Data Link | Source and destination MAC addresses | One local link | Client MAC to router's LAN MAC |
| Physical | No address | One link | Voltage or light signal |

Addresses are deliberately layered. A port number is only meaningful once the datagram has reached the right host; an IP address is only useful once the frame has reached the right next device. This nesting is why a single packet needs several addresses and why removing one layer of addressing breaks the whole process.

## A two-host trace through switches and routers

Consider the same scenario used in [[Data-Encapsulation-and-Decapsulation]]: a client at 192.168.1.10 requests a page from a server at 203.0.113.10. The client is attached to an access switch, which connects to the default gateway router. The router connects to the server's network.

```mermaid
flowchart LR
    subgraph A["Host A - 192.168.1.10"]
        direction TB
        A5["Application: GET /index.html"]
        A4["Transport: src port 49152, dst port 80"]
        A3["Network: src IP 192.168.1.10, dst IP 203.0.113.10, TTL 64"]
        A2["Data Link: src MAC client, dst MAC router LAN"]
        A1["Physical: signals"]
        A5 --> A4
        A4 --> A3
        A3 --> A2
        A2 --> A1
    end
    subgraph SW["Access switch"]
        S2["Layer 2: check FCS, learn source MAC, forward to router port"]
    end
    subgraph R["Default gateway router"]
        direction TB
        RL["Layer 2: receive frame, check FCS"]
        RN["Layer 3: check IP, TTL 64 to 63, choose next hop"]
        RO["Layer 2: build new frame with new MAC addresses"]
        RL --> RN
        RN --> RO
    end
    subgraph B["Host B - 203.0.113.10"]
        direction TB
        B1["Physical: signals"]
        B2["Data Link: destination MAC matches"]
        B3["Network: destination IP matches, protocol 6"]
        B4["Transport: port 80, sequence check"]
        B5["Application: web server parses HTTP"]
        B1 --> B2
        B2 --> B3
        B3 --> B4
        B4 --> B5
    end
    A1 --> S2
    S2 --> RL
    RO --> B1
    A4 -. "TCP peers exchange segments" .-> B4
    A3 -. "IP peers exchange datagrams" .-> B3
```

The solid path is the real journey. The dotted lines show the peer relationships: TCP on Host A exchanges a segment with TCP on Host B, and IP on Host A exchanges a datagram with IP on Host B. Neither conversation is direct; the headers travel down and up the stack.

At the switch, only the data link layer is involved. The switch checks the frame, learns which port the source MAC is on, and forwards the frame toward the router. It does not change the MAC addresses, the IP addresses, or the TTL. See [[Switch]].

At the router, the journey changes character. The router strips the incoming frame, reads the IP header, decrements the TTL, recomputes the header checksum, consults its routing table, and builds a new frame for the outgoing link. The IP datagram continues; its data link envelope does not. See [[Router]] and [[Routing-Fundamentals]].

At the server, decapsulation completes. The network layer hands the payload to TCP because the Protocol field is 6; TCP hands the reassembled bytes to port 80; the web server reads the HTTP request.

## What each device decapsulates

| Device | Highest layer it processes for forwarding | What it changes |
|---|---|---|
| Hub or repeater | Physical | Regenerates the signal; no frame awareness |
| Switch (Layer 2) | Data Link | Checks FCS, learns MACs, forwards frames; does not change them |
| Router | Network | Replaces the frame, decrements TTL, recomputes IP checksum |
| NAT device | Network and Transport | Rewrites IP addresses and ports, recomputes checksums |
| Firewall | Up to Application, depending on configuration | May filter or modify traffic at several layers |
| End host | Application | Removes all headers and delivers data to the process |

This table explains device names such as "Layer 2 switch" and "Layer 3 switch": the number is the highest layer the device uses to make forwarding decisions.

## Security checkpoints at each layer

Each layer offers a distinct place to observe, block, or authenticate traffic. Defence in depth means using several of them, so that a failure at one layer does not expose everything.

| Layer | Example attacks | Example controls |
|---|---|---|
| Physical | Cable tapping, jamming, hardware theft, environmental damage | Physical access control, locking racks, fiber instead of copper, shielding, monitoring |
| Data Link | MAC flooding, ARP spoofing, VLAN hopping, rogue DHCP server, STP abuse | Port security, 802.1X, DHCP snooping, dynamic ARP inspection, trunk hygiene, BPDU guard |
| Network | IP spoofing, route injection, floods, fragmentation abuse, TTL-based reconnaissance | Access control lists, reverse-path validation, route filtering, rate limiting, IPsec, ICMP filtering |
| Transport | Port scanning, SYN floods, sequence-number attacks, spoofed resets | Stateful firewalls, SYN cookies, randomised sequence numbers, TLS, connection limits |
| Session (real-world mapping) | Session hijacking, session fixation, ticket replay | Secure tokens, rotation after login, expiry, TLS resumption controls, re-authentication |
| Presentation (real-world mapping) | Encoding confusion, compression bombs, TLS downgrade | Input normalisation, decompression limits, disabling obsolete algorithms, certificate validation |
| Application | Injection, cross-site scripting, credential attacks, malicious uploads | Input validation, least privilege, patching, web application firewalls, multi-factor authentication |

> [!warning]+ Authorized environments only
>
> The attacks listed are described so you can recognise and defend against them. Practice only in your own lab, in Packet Tracer, or in an engagement with written permission. Do not scan, spoof, or flood systems you do not control.

The session and presentation rows are mapped to real mechanisms rather than to separate TCP/IP layers, because the internet suite has no dedicated layers for them. The distinction is explained in [[Session-Layer]], [[Presentation-Layer]], and [[OSI-vs-TCP-IP]]. For a broader view of layered defence, see the Network Security domain.

## Layering as a troubleshooting tool

The same stack that organises communication also organises diagnosis. Work from one end of the stack or the other rather than guessing.

```powershell
Test-NetConnection 192.168.1.1
Get-NetNeighbor
Get-NetTCPConnection -State Listen
```

- `Test-NetConnection` checks whether a host answers; it uses ICMP echo internally by default and can also test a TCP port with `-Port`. A failure suggests a physical, data link, or network problem, or a host firewall.
- `Get-NetNeighbor` shows the ARP cache, which is the IP-to-MAC mapping used on the local link. A missing or wrong entry points to a Layer 2 or addressing problem. On many systems the equivalent is `arp -a`.
- `Get-NetTCPConnection -State Listen` lists ports the local host is listening on. If no process is listening on the expected port, the connection will be refused even though the network is healthy.

A bottom-up approach starts at the physical layer and verifies each layer in turn. A top-down approach starts at the application and works down. Both work; the key is to change one thing at a time and to know which layer the symptom belongs to. The lab sequence in [[Troubleshooting-Network-Connectivity]] applies this method practically.

## Common misconceptions

- "The switch talks to the server." A Layer 2 switch only talks to the next device on each local link. The router re-creates the frame for the next link.
- "The IP address changes at each hop." It normally does not. MAC addresses change at each hop; IP addresses stay end to end unless NAT is used.
- "The router understands HTTP." A normal router forwards using the IP header. Firewalls, proxies, and load balancers may inspect higher layers.
- "Peer layers are directly connected." Only physical layers share a medium. All other peer conversations are carried inside headers that travel the full path.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Sections 1.1.2 and 1.3.3 on gateways, layering, and data units
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), Section 2.2 on the model of operation through an intermediate gateway
- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), peer-to-peer communication and layer services
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for following headers through the protocol stack in real captures
