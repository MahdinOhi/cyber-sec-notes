---
title: Data Encapsulation and Decapsulation
aliases:
  - Encapsulation and Decapsulation
  - How Data Moves Through the Layers
tags:
  - networking
  - network-models
  - encapsulation
  - pdus
  - fundamentals
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Data Encapsulation and Decapsulation

> [!info]+ Key idea
>
> Encapsulation is the process of wrapping data with control information as it moves down the layers on the sender; decapsulation is the reverse process on the receiver. Each layer adds a header that only its peer will read, and removes that header at the destination, so a web request becomes a segment, then a datagram, then a frame, then bits, and back again.

## The big picture

Imagine sending a letter inside a small envelope, then putting that envelope inside a larger labelled mailbag, then placing the mailbag on a truck. Each container has the address needed for the next stage of the journey. When the letter arrives, the recipient unpacks the layers in reverse order.

Networks do exactly this. The application creates a message. The transport layer adds a header with port numbers. The network layer adds a header with IP addresses. The data link layer adds a header with MAC addresses and a trailer with an error check. The physical layer turns the result into signals. At the receiver, each layer reads and removes the header meant for it, then passes the remainder upward.

The header is control information placed in front of the data. A trailer is control information appended after the data; the frame check sequence at the end of an Ethernet frame is the usual example. The payload is the data carried by a particular layer, which is the protocol data unit (PDU) from the layer above. See [[PDUs-Protocol-Data-Units]].

```text
On the wire, one Ethernet frame contains all the headers:
+--------------------------------------------------------------+
| Ethernet header | IP header | TCP header | HTTP request | FCS |
+--------------------------------------------------------------+
                  \_____________________________________/
                   this whole part is the Ethernet payload

At the receiving host:
  Ethernet -> verifies FCS, removes header and trailer
  IP       -> checks destination address and TTL, removes header
  TCP      -> uses port number, checks sequence, removes header
  HTTP     -> parses GET /index.html HTTP/1.1
```

The physical layer also adds a preamble and a start-of-frame delimiter before the frame so the receiver can synchronise its clock. These are not part of the frame that the data link layer sees.

## Going down the stack: encapsulation step by step

1. The application creates data.
   - A browser constructs an HTTP request such as `GET /index.html HTTP/1.1` with header fields. At this point it is just application data (often called a message).

2. The transport layer adds its header.
   - For TCP, the header includes a source port, a destination port, a sequence number, an acknowledgment number, flag bits, a window size, and a checksum.
   - The result is a TCP segment. The source port identifies the browser's temporary endpoint; the destination port identifies the web service on the server. See [[TCP]] and [[Transport-Layer]].

3. The network layer adds its header.
   - IPv4 prepends a header containing the source and destination IP addresses, a protocol number (6 for TCP), a time-to-live value, and a header checksum.
   - The result is an IP datagram. The router that forwards it will look at these fields, not at the TCP header. See [[IP]] and [[Network-Layer]].

4. The data link layer adds a header and a trailer.
   - Ethernet adds a destination MAC address, a source MAC address, and an EtherType (0x0800 for IPv4), then appends a four-byte FCS calculated over the frame.
   - The destination MAC is the address of the next device on this link, usually the default gateway router, not the final server. The result is a frame. See [[Data-Link-Layer]] and [[MAC-Addressing]].

5. The physical layer encodes and transmits.
   - The NIC serialises the bits, maps them to symbols, and drives the medium as electrical voltages, light pulses, or radio waves. The physical layer has no idea that these bits once were an HTTP request. See [[Physical-Layer]].

```mermaid
flowchart TB
    D["Application data: HTTP request"] --> T["Add TCP header = segment"]
    T --> I["Add IP header = datagram"]
    I --> L["Add Ethernet header and FCS = frame"]
    L --> P["Encode as bits and symbols"]
    P --> Q["Signals travel across the medium"]
    Q --> R["Receive bits and symbols"]
    R --> S["Verify FCS, remove Ethernet header"]
    S --> U["Check IP address and TTL, remove IP header"]
    U --> V["Use port and sequence, remove TCP header"]
    V --> W["Application receives the original request"]
```

## Coming up the stack: decapsulation step by step

The receiver performs the mirror image of each step, and each layer performs specific checks before passing data upward.

1. The physical layer recovers bits.
   - It senses the signal, recovers timing, and reconstructs the bit stream. It cannot tell whether the bits are correct.

2. The data link layer checks the frame.
   - It recomputes the CRC and compares it with the FCS. A mismatch means the frame is silently discarded.
   - It reads the destination MAC address: if it is not this interface's address, a broadcast, or a subscribed multicast address, the frame is discarded.
   - It strips the header and trailer and passes the payload upward according to the EtherType.

3. The network layer checks the datagram.
   - It verifies the IP header checksum. A failure means the datagram is discarded.
   - It checks the destination IP address. If this host is not the destination and it is not configured to forward, the datagram is dropped.
   - It checks the time-to-live. At a router, TTL is decremented; if it reaches zero, the datagram is destroyed and an ICMP time-exceeded message may be sent.
   - It uses the Protocol field to hand the payload to TCP (6), UDP (17), ICMP (1), or another protocol.

4. The transport layer delivers to a process.
   - TCP checks the checksum, uses the sequence number to place the data in order, detects duplicates, and acknowledges receipt.
   - It reads the destination port and delivers the payload to the matching socket. If no application is listening, TCP sends a reset.

5. The application interprets the message.
   - The web server process parses the HTTP request line and headers and decides what response to produce.

> [!note]+ Peer layers, real headers
>
> The transport layer on the sender added the port number, and the transport layer on the receiver read it. Neither layer called the other directly. The header travelled down and up through the whole stack. This is the peer-to-peer illusion described in [[Network-Layering-and-Communication-Flow]].

## MTU, fragmentation, and MSS

Encapsulation is constrained by the maximum transmission unit (MTU): the largest packet a link can carry. Standard Ethernet has an MTU of 1500 bytes. Since a normal IPv4 header is 20 bytes and a normal TCP header is 20 bytes, the largest TCP payload on standard Ethernet is about 1460 bytes, the maximum segment size (MSS).

If an IP datagram is larger than the MTU of the next link, two things can happen:

- If the don't-fragment flag is not set, IPv4 may split the datagram into fragments. Each fragment has its own IP header with an identification value, flags, and a fragment offset. The destination reassembles them. See [[Network-Layer]] and RFC 791.
- If the don't-fragment flag is set, the router drops the datagram and sends an ICMP fragmentation-needed message to the source. Path MTU Discovery uses this exchange to learn the largest safe datagram size.

IPv6 does not allow routers to fragment packets. The source must discover the path MTU and send packets that fit. Application protocols that send large messages rely on transport segmentation and path MTU discovery rather than network layer fragmentation.

## Full worked example: one web request

### Scenario

A client with IP address `192.168.1.10` and MAC address `00:11:22:33:44:AA` is on a LAN whose default gateway router has LAN MAC `00:11:22:33:44:01`. The client requests `http://203.0.113.10/index.html`. The server at `203.0.113.10` has MAC `00:AA:BB:CC:DD:10` on its own LAN. The addresses in the `203.0.113.0/24` range are reserved for documentation, so they are safe to use in a notebook example.

The path is: client → access switch → default gateway router → server network → server.

### Step 1: Resolve the name

If the user typed a name rather than an IP address, the browser first uses DNS. A DNS query is itself an application message that is encapsulated down the stack, usually as a UDP datagram to port 53. The answer supplies `203.0.113.10`. See [[DNS]] and [[DNS-Services]].

### Step 2: Establish a transport connection

The browser opens a TCP connection to the server on port 80 (or port 443 for HTTPS, with TLS added between HTTP and TCP). The three-way handshake exchanges SYN, SYN-ACK, and ACK segments, each one encapsulated in an IP datagram and an Ethernet frame. The client chooses an ephemeral source port, for example 49152. See [[TCP-Three-Way-Handshake]] and [[HTTPS]].

### Step 3: Build and encapsulate the request

| Layer | What is added | Key values in this example |
|---|---|---|
| Application | HTTP request | `GET /index.html HTTP/1.1`, Host header |
| Transport | TCP header | Source port 49152, destination port 80, ACK and PSH flags, sequence and acknowledgment numbers |
| Network | IPv4 header | Source `192.168.1.10`, destination `203.0.113.10`, TTL 64, protocol 6 |
| Data Link | Ethernet header and FCS | Source MAC `00:11:22:33:44:AA`, destination MAC `00:11:22:33:44:01`, EtherType 0x0800 |
| Physical | Signals | Bits encoded onto the copper pair |

Notice the two different destination addresses. The IP destination is the final server. The Ethernet destination is the router, because on this link the router is the next device that can help. This distinction is the single most important idea in encapsulation.

### Step 4: The switch forwards the frame

The access switch receives the frame on a port. It notes that source MAC `00:11:22:33:44:AA` is reachable through that port, looks up destination MAC `00:11:22:33:44:01`, and forwards the frame only out the port leading to the router. It checks the FCS and discards the frame if it is damaged. It does not change the MAC addresses, the IP addresses, or the TTL.

### Step 5: The router forwards the datagram

The router receives the frame on its LAN interface and decapsulates it far enough to read the IP header. It then:

1. Checks the IP header checksum and destination address.
2. Decrements TTL from 64 to 63 and recomputes the header checksum.
3. Looks up `203.0.113.10` in its routing table and selects the outgoing interface and next hop.
4. Builds a completely new Ethernet frame. The source MAC is now the router's outgoing interface MAC, and the destination MAC is the next hop toward the server (the server's own MAC if the server is directly connected).
5. Calculates a new FCS and transmits the frame.

The IP header and everything above it are carried unchanged, apart from the TTL and checksum. The Ethernet header and trailer are replaced. See [[Router]] and [[Routing-Tables]].

### Step 6: The server decapsulates

The server's NIC receives the frame. The data link layer verifies the FCS and checks the destination MAC, then passes the IP datagram upward. IP checks the header and sees that the packet is for this host and that the protocol field is 6. TCP uses destination port 80 to find the listening web server socket, checks the sequence numbers, and delivers the HTTP request. The web server application reads `GET /index.html` and prepares a response.

### Step 7: The response returns

The server builds an HTTP response, and the entire process runs in reverse. Source and destination ports swap, as do IP addresses and MAC addresses at each hop. Each router decrements the TTL again. Eventually the response reaches the browser, which decapsulates it and renders the page.

```mermaid
sequenceDiagram
    participant C as Client 192.168.1.10
    participant S as Access switch
    participant R as Default gateway router
    participant W as Web server 203.0.113.10
    C->>S: Frame with dst MAC = router MAC
    S->>R: Forward on correct port after FCS check
    Note over R: Strip frame, TTL 64 to 63, build new frame
    R->>W: New frame with dst MAC = server MAC
    Note over W: Decapsulate up to HTTP request
    W->>R: Response datagram in a new frame
    Note over R: TTL decremented again, new frame for client LAN
    R->>S: Response frame toward client
    S->>C: Frame delivered to client NIC
```

## What changes and what stays the same

| Field | At the client | After the switch | After the router |
|---|---|---|---|
| Ethernet source MAC | Client MAC | Unchanged | Router's outgoing interface MAC |
| Ethernet destination MAC | Router's LAN MAC | Unchanged | Next hop MAC |
| IP source address | 192.168.1.10 | Unchanged | Unchanged, unless NAT is applied |
| IP destination address | 203.0.113.10 | Unchanged | Unchanged, unless NAT is applied |
| TTL | 64 | 64 | 63 |
| IP header checksum | Computed by client | Unchanged | Recomputed after TTL change |
| TCP source and destination ports | 49152 to 80 | Unchanged | Unchanged |
| FCS | Computed for the first link | Checked, frame forwarded | New frame, new FCS |

This table explains why troubleshooting is layer-specific. A wrong MAC address fails on the local link; a wrong IP address fails at routing; a wrong port reaches the host but no service.

> [!note]+ NAT is the exception
>
> If the router performs Network Address Translation, the source IP address and source port can be rewritten, and the IP and TCP checksums are recomputed. The end-to-end picture still holds, but the addresses visible on the two sides of the router differ. See [[NAT]] and [[PAT]].

## Observing encapsulation in a lab

In Wireshark, select any captured packet and expand each section of the packet details pane. You will see the Ethernet header, the IP header, the TCP or UDP header, and the application protocol, arranged exactly as the diagram shows. This is the fastest way to make encapsulation concrete.

A safe lab sequence is to capture your own traffic and open [[Understanding-Ethernet-Frames]], [[Analyzing-DNS]], [[Analyzing-TCP-Three-Way-Handshake]], and [[Inspecting-HTTP-and-HTTPS]]. Capture only on networks you own or administer.

## Common misconceptions

- "Each router removes all headers." It replaces the data link header and trailer with new ones for the outgoing link. The IP header stays, apart from TTL and checksum.
- "Encapsulation encrypts the data." It only wraps data with control information. Encryption is a separate function provided by TLS or similar protocols.
- "The switch needs the IP address to forward." A regular Layer 2 switch uses the destination MAC address. Layer 3 switches add routing, but that is a different function.
- "The router reads the port number to choose the path." Ordinary IP forwarding uses the destination IP address and the routing table. Firewalls and NAT devices may also inspect ports.
- "Bits, frames, and packets are interchangeable words." They describe different layers. See [[PDUs-Protocol-Data-Units]] for precise definitions.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 1.3.3 for the definitions of frame, packet, datagram, message, and segment, and Section 3.3 for fragmentation and reassembly
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), IPv4 header, TTL, fragmentation, and reassembly
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793), TCP header and segmentation behavior
- [IEEE 802.3 Ethernet Working Group](https://www.ieee802.org/3/), official Ethernet frame and MTU standards
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), packet details panes and protocol dissection
