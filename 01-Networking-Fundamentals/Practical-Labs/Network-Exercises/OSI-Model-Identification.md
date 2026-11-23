---
title: OSI Model Identification — Exercises
aliases:
  - OSI Model Identification Exercises
  - OSI Layer Identification Practice
  - OSI Model Practice Problems
tags:
  - networking
  - exercises
  - osi-model
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# OSI Model Identification — Exercises

> [!info]+ Key idea
>
> These exercises train you to look at a device, protocol, address, or symptom and name the OSI layer it belongs to. Fast, accurate layer identification is the foundation of packet analysis and troubleshooting. Review [[OSI-Model]], [[TCP-IP-Model]], and [[PDUs-Protocol-Data-Units]] before you start.

## Instructions

Work through every question in the Questions section before you open the Solutions section. The solutions are deliberately kept in a separate part of this note so you can test yourself honestly.

1. Read each scenario or item carefully and write down your answer in a scratch file.
2. For identification questions, give the layer number and layer name. If a protocol genuinely spans two layers, say so and explain why.
3. For PDU questions, give the exact protocol data unit (the name of the data packet at that layer).
4. For symptom questions, name the most likely layer first, then the specific clue that gave it away.
5. Attempt all Foundation questions first, then Intermediate, then Challenge. Do not peek at the answers until you have finished a whole difficulty group.
6. When you check your answers, read the method in the solution, not just the final layer number. The reasoning is what you are learning.
7. If you miss a question, open the linked theory note and re-read the relevant section before moving on.

> [!tip]+ Quick recall chart
>
> Keep this mental ladder in your head: Layer 1 physical (bits, cables, hubs), Layer 2 data link (frames, MAC addresses, switches), Layer 3 network (packets, IP addresses, routers), Layer 4 transport (segments or datagrams, TCP and UDP, ports), Layer 5 session, Layer 6 presentation, Layer 7 application (HTTP, DNS, and other user-facing protocols). The top three layers are often treated as one application layer in the simpler [[TCP-IP-Model]].

---

## Questions

### Foundation

1. Name the OSI layer and the PDU for each of the following: a, a network cable carrying electrical signals; b, an Ethernet frame; c, an IPv4 packet; d, a TCP segment; e, an HTTP request.

2. For each device, name the layer at which it primarily operates and give one sentence explaining why: hub, switch, router, firewall, access point.

3. At which layer does each of these addresses live: a 48-bit MAC address, a 32-bit IPv4 address, a TCP port number?

4. Which OSI layer is responsible for error detection using a Frame Check Sequence (FCS, a checksum attached to an Ethernet frame)?

5. Which layer does a router use when it decrements the TTL (Time to Live, a field that limits how many routers a packet can cross) in an IP packet?

6. Match each protocol to its OSI layer: ARP, ICMP, TCP, UDP, DNS, DHCP, HTTP, IP.

### Intermediate

7. A colleague says "ARP is a Layer 3 protocol because it resolves IP addresses." Explain why this is misleading and state the layer ARP really operates at.

8. You capture a frame in Wireshark and see an EtherType value of `0x0800`. At which layer is this field, and what does the value tell you?

9. A switch learns that MAC address `00:0C:29:AA:BB:CC` is on port 4 by reading the source address of incoming frames. Which layer is this behavior, and what is the name of the table it builds?

10. During the three-way handshake you see a packet with the SYN flag set and destination port 443. Name the layers involved in producing (a) the flags, (b) the port number, and (c) the encrypted data that will follow.

11. A load balancer forwards requests based on the URL path in an HTTP request. Another load balancer forwards based only on the destination IP and port. Which OSI layer does each operate at?

12. Encryption for HTTPS is provided by TLS (Transport Layer Security, a cryptographic protocol). In the OSI model the encryption and decryption work is usually assigned to which two layers, and why is the answer not simply "Layer 4"?

13. Put these steps in the order they happen when a computer sends a web request, and label the layer for each: adding an IP header, converting bits to signals on the wire, adding an Ethernet header, creating an HTTP request, adding a TCP header.

### Challenge

14. A packet capture shows the following layers in order: Ethernet header, IPv4 header, ICMP header, ICMP payload. A student claims this capture is invalid because ICMP requires a transport header. Explain why the student is wrong, using layer concepts.

15. A network engineer says "the problem is at Layer 8." This is slang for a user or policy problem, not a real OSI layer. Give two genuine Layer 1 through Layer 7 problems that could produce the same symptom of "the application will not load," and explain how you would distinguish them.

16. Trace a single ping from your computer to a website, naming the PDU at each layer on the way down the sending stack and the PDU at each layer on the way up the receiving stack. Where does the frame become a packet again, and which device does that?

---

---

## Solutions

### Foundation — worked answers

1. Method: match the "name" of the data to the layer that defines that name.
   - a. Physical (Layer 1); PDU = bits. Electrical, optical, or radio signals carry individual bits.
   - b. Data Link (Layer 2); PDU = frame. Ethernet defines frames.
   - c. Network (Layer 3); PDU = packet (also called a datagram in IPv4 documentation).
   - d. Transport (Layer 4); PDU = segment for TCP (UDP uses the word datagram).
   - e. Application (Layer 7); PDU = data or message. HTTP messages are often called requests and responses.

2. Method: identify what addressing or forwarding each device uses.
   - Hub: Layer 1. It repeats electrical signals to every port and understands no addresses at all.
   - Switch: Layer 2. It forwards frames using MAC addresses.
   - Router: Layer 3. It forwards packets using IP addresses.
   - Firewall: commonly Layer 3 and Layer 4, because it filters by IP address and port; a next-generation or web application firewall also inspects Layer 7. State the layers, not just one.
   - Access point: Layer 2 for frame forwarding on the wireless LAN, and Layer 1 for the radio signal itself. It bridges Wi-Fi clients into a wired Ethernet LAN.

3. Method: think about what consumes the address.
   - MAC address: Layer 2, used to deliver a frame on the local link.
   - IPv4 address: Layer 3, used to route a packet end to end.
   - TCP port number: Layer 4, used to deliver a segment to the correct application process.

4. Layer 2. The Ethernet frame carries a 4-byte FCS computed with a cyclic redundancy check (CRC, a mathematical checksum). If the CRC does not match, the frame is silently discarded. This is error detection only, not correction, and it is local to one link.

5. Layer 3. TTL is a field inside the IP header. Each router that forwards the packet subtracts one. When it reaches zero the router discards the packet and sends an ICMP Time Exceeded message. See [[IP]] and [[ICMP]].

6. ARP: Layer 2 (often called Layer 2.5 because it bridges L2 and L3). ICMP: Layer 3. TCP: Layer 4. UDP: Layer 4. DNS: Layer 7. DHCP: Layer 7. HTTP: Layer 7. IP: Layer 3. See [[ARP]], [[ICMP]], [[TCP]], [[UDP]], [[DNS]], [[DHCP]], and [[HTTP]].

### Intermediate — worked answers

7. Method: separate the address being resolved from the mechanism doing the resolving. ARP asks "which MAC address owns this IPv4 address?" The question mentions an IP address, but the ARP request and reply are Ethernet frames sent to the broadcast MAC address and they never cross a router. Because the protocol is confined to one local link and uses MAC addressing, it belongs at Layer 2. Calling it Layer 3 confuses the address it resolves with the layer it operates at. See [[ARP]] and [[Data-Link-Layer]].

8. EtherType is a field in the Ethernet header, so it is Layer 2. The value `0x0800` means the frame's payload is an IPv4 packet. Related values you will see are `0x0806` for ARP and `0x86DD` for IPv6. See [[Data-Encapsulation-and-Decapsulation]].

9. Layer 2 behavior. The switch builds a MAC address table (also called a content-addressable memory or CAM table) mapping MAC addresses to physical ports. It learns from source MAC addresses and uses the destination MAC address to decide where to forward the frame. See [[Switch]] and [[MAC-Addressing]].

10. Method: assign each field to the layer that wrote it.
    - a. The SYN flag is in the TCP header, so Layer 4. It signals "synchronize sequence numbers" and starts the connection.
    - b. Destination port 443 is also in the TCP header, Layer 4. That value identifies HTTPS.
    - c. The encrypted application data is produced by TLS at the presentation/session boundary (Layers 6 and 5) and handed to the application at Layer 7. The bytes travel inside Layer 4 segments, but the encryption itself is not a TCP function. See [[TCP-Three-Way-Handshake]] and [[HTTPS]].

11. Method: look at the information used to make the forwarding decision.
    - URL path is part of an HTTP request, so that load balancer works at Layer 7 (an application load balancer).
    - Destination IP and port are Layer 3 and Layer 4 information, so that load balancer works at Layer 4 (a network or transport load balancer).

12. TLS is usually placed at Layers 5 and 6 in the OSI model: the session layer manages the ongoing encrypted session, and the presentation layer handles encryption, decryption, and data formatting. HTTPS itself is an application (Layer 7) protocol. The answer is not simply Layer 4 because TCP at Layer 4 only provides a reliable byte stream; it knows nothing about certificates or encryption. TLS happens to sit between the application and TCP, which is why people loosely call it a "Layer 4.5" technology. See [[HTTPS]] and [[TCP-IP-Model]].

13. Correct order, top to bottom of the sending stack:
    1. Create an HTTP request (Layer 7).
    2. Add a TCP header, creating a segment (Layer 4).
    3. Add an IP header, creating a packet (Layer 3).
    4. Add an Ethernet header and trailer, creating a frame (Layer 2).
    5. Convert the bits into signals on the wire (Layer 1).
    This process is encapsulation. Decapsulation is the reverse at the receiver. See [[Data-Encapsulation-and-Decapsulation]].

### Challenge — worked answers

14. Method: check whether ICMP needs a transport header. ICMP is a Layer 3 protocol carried directly inside IP; its IP protocol number is 1. It has its own 8-byte header and does not use TCP or UDP ports. So Ethernet + IPv4 + ICMP is a perfectly valid stack. The student's mistake is assuming that all traffic must have a Layer 4 header. ARP and ICMP are the two common exceptions beginners meet, and IPv6 Neighbor Discovery is another. See [[ICMP]] and [[Network-Layering-and-Communication-Flow]].

15. Any two of these would work, as long as you explain the distinguishing test:
    - Layer 1: a loose or damaged cable. Test by checking link lights and swapping the cable.
    - Layer 2: a wrong VLAN or a switch port in the wrong VLAN. Test by checking the switch port configuration and looking for the MAC address in the CAM table.
    - Layer 3: a wrong default gateway or subnet mask. Test with `ipconfig` (Windows) or `ip addr` (Linux), then ping the gateway.
    - Layer 4: a firewall blocking the service port. Test by checking firewall rules or trying the service from another network.
    - Layer 7: a misconfigured web application or expired TLS certificate. Test by checking server logs and the certificate in a browser.
    The systematic approach is to test one layer at a time, moving from physical upward or from application downward. See [[Network-Troubleshooting-Scenarios]].

16. On the way down (sending host): HTTP request data (Layer 7) becomes a TCP segment (Layer 4), becomes an IP packet (Layer 3), becomes an Ethernet frame (Layer 2), becomes bits on the wire (Layer 1). On the way up at the receiving host: bits (Layer 1) are rebuilt into a frame (Layer 2), the frame is stripped to a packet (Layer 3), the packet is stripped to a segment (Layer 4), and the segment is stripped to the ICMP/HTTP payload delivered to the application (Layer 7). A packet "becomes" a frame again at each router: the router removes the incoming Layer 2 frame, examines the Layer 3 packet, then builds a brand new Layer 2 frame for the next link. The IP packet keeps its identity across routers; the frame does not. See [[Router]] and [[PDUs-Protocol-Data-Units]].

---

## References

Internal theory notes in this vault:

- [[OSI-Model]] — the seven-layer reference model and what each layer does.
- [[TCP-IP-Model]] and [[OSI-vs-TCP-IP]] — the practical four-layer model and how it maps to OSI.
- [[PDUs-Protocol-Data-Units]] — segments, packets, frames, and bits.
- [[Data-Encapsulation-and-Decapsulation]] — how headers are added and removed.
- [[ARP]], [[ICMP]], [[IP]], [[TCP]], [[UDP]], [[DHCP]], [[DNS]], [[HTTP]] — protocols used in the questions above.

Primary sources:

- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
- [Cisco Documentation](https://www.cisco.com/c/en/us/support/index.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
