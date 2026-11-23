---
title: PDUs Protocol Data Units
aliases:
  - Protocol Data Units
  - PDU Names at Each OSI Layer
tags:
  - networking
  - network-models
  - osi
  - terminology
  - pdus
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# PDUs Protocol Data Units

> [!info]+ Key idea
>
> A protocol data unit (PDU) is the unit of data that peer layers exchange: data at the top layers, a segment or datagram at transport, a packet or datagram at network, a frame at data link, and bits at physical. Each layer wraps the PDU from the layer above with its own header, which is why the name changes as data moves down the stack.

## What a PDU is

A protocol data unit is a block of data defined at a particular layer of a networking model. It has two parts:

- Protocol control information (PCI): the layer's header, which carries the instructions that peer layers at that layer understand.
- A service data unit (SDU): the data handed down from the layer above.

Peer layers communicate by exchanging PDUs. The transport layer on one host creates a TCP segment that the transport layer on the other host interprets. The data link layer creates a frame that the data link layer on the next device interprets. The PDU is the vocabulary each layer uses with its peer. See [[Network-Layering-and-Communication-Flow]].

## SDU and PDU: the relationship

The terminology is easier than it looks. When layer N receives data from layer N+1, that data is its service data unit, because it is a service the upper layer is asking it to carry. Layer N adds its own header to create its protocol data unit. That PDU is then handed down as the SDU for layer N-1.

```text
Layer N   : [ N header | N SDU ]                    = N PDU
Layer N-1 : [ N-1 header | (N header | N SDU) ]     = N-1 PDU
                            ^ the N PDU is the N-1 SDU

Concrete example:
  HTTP request                                (application data)
  -> [ TCP header | HTTP data ]               = TCP segment
  -> [ IP header  | TCP segment ]             = IP datagram / packet
  -> [ Eth header | IP datagram | FCS ]       = Ethernet frame
  -> encoded as bits and sent as signals
```

In short: one layer's PDU becomes the next layer's SDU. The same bytes acquire a different name because a new header has been wrapped around them.

## PDU names by layer

| OSI layer | PDU name | Notes |
|---|---|---|
| 7 Application | Data or message | Also called the application PDU |
| 6 Presentation | Data | No distinct widely used name |
| 5 Session | Data | No distinct widely used name |
| 4 Transport | Segment (TCP) or datagram (UDP) | RFC 1122 also uses "message" for either |
| 3 Network | Packet or IP datagram | "Datagram" for the end-to-end unit, "packet" for what is handed to the link |
| 2 Data Link | Frame | Header, payload, and trailer such as the FCS |
| 1 Physical | Bits, or symbols | Not a PDU in the strictest sense, but universally called bits |

The top three layers are often grouped simply as "data" because no separate, widely adopted PDU names exist for them. This is not an oversight: those layers pass information to the transport layer as an undifferentiated byte stream.

## The layers in detail

### Data

At the application, presentation, and session layers, the unit is generally just called data. An HTTP request, a DNS query, or a serialized JSON document is application data before the transport layer adds a header. RFC 1122 uses the word "message" in a general sense for a transport unit plus application data, so you may see both terms.

### Segment and datagram at the transport layer

TCP produces a segment: a TCP header followed by application data. UDP produces a datagram: a UDP header followed by application data. RFC 1122 defines a segment specifically for TCP and uses "message" as the generic transport term. The distinction matters when reading specifications; a "TCP datagram" is not standard terminology. See [[TCP]], [[UDP]], and [[Transport-Layer]].

### Packet and datagram at the network layer

IP produces a datagram: an IP header followed by transport data. This is the end-to-end unit that retains its identity across the journey, except for fragmentation. See [[IP]] and [[Network-Layer]].

### Frame at the data link layer

A frame is the unit transmitted on a single link. It consists of a data link header, the packet from the network layer as payload, and usually a trailer containing a frame check sequence. Ethernet frames, Wi-Fi frames, and PPP frames are different implementations of the same idea. A frame is discarded at each router and replaced with a new one for the next link. See [[Data-Link-Layer]].

### Bits at the physical layer

The physical layer does not deal in structured units. It turns the frame into a sequence of symbols (electrical levels, light pulses, or radio states) and sends them across the medium. Strictly speaking, "bits" is a convenient name rather than a PDU with a header, but the term is used everywhere. See [[Physical-Layer]].

## The packet versus datagram confusion

This is the single most common terminology problem in networking. There are three legitimate uses of the words.

1. The strict RFC 1122 use. In Section 1.3.3, RFC 1122 defines an IP datagram as the unit of end-to-end transmission in IP, and a packet as the unit of data passed across the interface between the internet layer and the link layer. A packet may be a complete IP datagram or one fragment of it. Under this definition, datagram and packet can refer to different things at different moments in a datagram's life.

2. The protocol-name use. "Datagram" emphasises a connectionless, self-contained message. That is why the protocols are called User Datagram Protocol and Internet Protocol datagram. TCP, being connection-oriented with a byte-stream abstraction, uses "segment" instead.

3. The everyday use. Most engineers use "packet" as a loose umbrella word for any block of network data, regardless of layer. Wireshark calls the unit it captures a "frame" because it is looking at the link layer, and inside that frame it displays the packet and segment.

> [!tip]+ A practical rule
>
> Use "segment" when you mean TCP, "UDP datagram" when you mean UDP, "IP datagram" when you mean the end-to-end network unit, "packet" when you mean something forwarded by IP or when speaking loosely, "frame" when you mean a link layer unit, and "bits" for the physical medium. If precision matters, state the layer as well.

## How the names appear in a capture

When you open a capture in Wireshark, the packet details pane typically shows nested sections named Ethernet, Internet Protocol, Transmission Control Protocol, and HTTP. Those sections correspond exactly to the frame, packet, segment, and data described here. Following a single request through those sections is the best way to fix the vocabulary in mind. See [[Data-Encapsulation-and-Decapsulation]] and [[Understanding-Ethernet-Frames]].

## Common misconceptions

- "A packet and a frame are the same thing." A frame contains a packet; the frame belongs to the local link, while the packet has an end-to-end destination.
- "TCP sends packets." TCP sends segments; IP carries them in datagrams, which become link layer frames. Calling everything a packet is common but imprecise.
- "Encapsulation changes the name, so it changes the data." The application data is unchanged; only headers and trailers are added and removed. See [[Data-Encapsulation-and-Decapsulation]].
- "All layers have a special PDU name." Only transport, network, data link, and physical do in common usage.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 1.3.3 for the precise definitions of message, segment, IP datagram, packet, frame, and MTU
- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), for the SDU, PCI, and PDU model
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), for the IP datagram and fragmentation fields
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793), for the TCP segment
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for frame and protocol hierarchy display
