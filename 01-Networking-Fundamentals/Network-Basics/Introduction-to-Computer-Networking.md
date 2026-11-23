---
title: Introduction to Computer Networking
aliases:
  - Network Basics Orientation
  - Why Networks Matter
tags:
  - networking
  - introduction
  - fundamentals
  - cybersecurity
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Computer Networking

> [!info]+ Key idea
>
> A computer network is the foundation of almost everything a cybersecurity professional does. This note orients you to the whole series: why networks matter, how to study them, the six modules you will work through, and one concrete story of what happens when you open a website.

The roadmap for the entire series lives in [[LEARNING-PLAN]]. Read it alongside this note. The model that organizes all network communication is introduced properly in [[OSI-Model]], but you will meet a simple version of it here so the website story makes sense.

## Why networks matter to cybersecurity

Cybersecurity is not only about malware, passwords, and encryption. At its core, almost every digital attack and almost every digital defense happens across a network. An attacker sends packets to exploit a vulnerable service. A defender reads firewall logs, packet captures, and intrusion alerts. A forensic analyst reconstructs an incident from network timestamps. None of that is possible if you cannot picture how data actually moves between machines.

Think of a network as the road system of the digital world. If you do not know how roads, traffic lights, and addresses work, you cannot investigate a traffic accident, design a safer intersection, or understand how a delivery reached the wrong address. Networking knowledge gives you that mental map.

> [!tip]+ The cybersecurity payoff
>
> - Reading a packet capture requires knowing what each layer of a packet contains.
> - Port scanning and service enumeration depend on how protocols and ports behave.
> - Firewall rules, NAT, and routing are written in terms of network addresses and paths.
> - Attacks such as ARP spoofing, broadcast storms, and DNS amplification are network attacks. You cannot defend against what you cannot see.

This is why networking is Module 01. Every later domain in the vault — network security, penetration testing, digital forensics, and web security — builds on the vocabulary you learn here.

## How to study this subject

Beginners often try to memorize terms such as "router," "packet," and "subnet" without ever building a mental picture. That approach fails because the terms only make sense in relationship to one another. Use the following method instead.

1. Learn the picture before the name. Understand what problem a device or protocol solves, then attach the technical term to it.
2. Follow one packet. Whenever a process feels abstract, trace a single unit of data from the application that created it, down through the layers, across the wire, and back up at the receiver.
3. Connect every idea to a layer. The layered model in [[OSI-Model]] is the organizing framework for the whole series. Ask "which layer does this happen at?" for every new topic.
4. Use the lab to confirm the theory. Module 06 labs let you watch real packets in Wireshark and build real networks in Packet Tracer. Do not start there; use them after the relevant theory.
5. Work in an isolated lab. Everything practical in this series assumes a personal virtual machine, local software, or a Packet Tracer file. Never test against systems you do not own or have written permission to test.

> [!warning]+ A common misconception
>
> Networking is not a list of acronyms to memorize. It is a set of layered, connected mechanisms. If you can explain the "why" behind a mechanism, the acronyms become labels you remember naturally.

## Map of the six modules

The series is split into six modules. The first five build theory; the sixth applies it.

| Module | Topic | What it gives you |
|---|---|---|
| Module 01 | Network Basics | The vocabulary and mental picture: what a network is, its parts, shapes, devices, and performance ideas. |
| Module 02 | Network Models | The layered frameworks (OSI and TCP/IP) and how data is wrapped and unwrapped at each layer. |
| Module 03 | Protocols | The actual rules devices follow at each layer, such as TCP, UDP, HTTP, DNS, DHCP, ARP, and IP. |
| Module 04 | Addressing and Routing | How devices are identified and how packets find their path across networks. |
| Module 05 | Network Services | How protocols are packaged into services people use, plus ports, deployment patterns, and misconfigurations. |
| Module 06 | Practical Labs | Observation, building, and troubleshooting in Wireshark and Packet Tracer. |

The modules are ordered by dependency, not by difficulty alone. Module 01 comes first because later notes freely use words such as node, packet, bandwidth, and broadcast. Module 02 comes next because protocols are described by the layer they operate at, and you cannot understand "Layer 3 protocol" before knowing what Layer 3 means. Modules 03 and 04 are studied side by side. Module 05 follows them because a service is a protocol plus real-world configuration. Module 06 comes last so every packet and command has already been explained.

## A concrete story: what happens when you open a website

Suppose you type `https://www.example.com` into a browser and press Enter. A surprising amount of networking happens in a fraction of a second. This story ties together ideas you will meet throughout the series. Do not worry about the details yet; focus on the sequence.

1. Your device needs an address. Before it can communicate, it needs an IP address (a numerical network address) and a subnet mask (a value that defines the local neighborhood). It usually obtains these automatically from DHCP (Dynamic Host Configuration Protocol), which you will study in Module 03. It also learns the address of its default gateway — the local router that leads to other networks, covered in [[Gateway]].

2. The name must become a number. Humans use names; networks route by numbers. Your device asks DNS (Domain Name System) to translate `www.example.com` into an IP address. DNS may ask several servers in sequence before it gets the answer.

3. Your device decides where to send the data. Using the destination IP address and its own subnet mask, it decides whether the server is on the local network or a remote one. A remote destination means the traffic must go to the default gateway.

4. Data is wrapped in layers. The browser's request is broken into chunks. Each chunk gets a TCP header (for reliable delivery), then an IP header (for addressing), then an Ethernet frame (for the local link). This wrapping is called encapsulation, and it is the subject of Module 02. Each wrapped unit has a name at each layer — a segment at the transport layer, a packet at the network layer, and a frame at the data-link layer.

5. The local network delivers the frame. Inside your local network, devices find one another using MAC addresses (hardware addresses burned into network interfaces). A switch uses those MAC addresses to forward the frame to the correct port. You will study this in [[Switch]].

6. Routers carry it across the internet. Each router along the path reads the destination IP address, looks it up in its routing table, and forwards the packet to the next router. This is the job of a [[Router]] and the topic of Module 04. The packet may cross many routers owned by many organizations.

7. The server responds. The web server receives the request and sends back the webpage in the reverse process, with responses traveling back through the same layered machinery to your browser.

8. Your browser renders the page. The browser assembles the response, requests additional resources such as images, and draws the page on your screen.

> [!note]+ What to notice in the story
>
> Notice that no single device does everything. Your computer, a switch, several routers, DNS servers, and the web server each perform one part. Networking is the study of how these parts cooperate. Security questions then appear at every step: Is the DNS answer trustworthy? Is the connection encrypted? Is the default gateway the real one or an attacker impersonating it?

## How to use this note

Treat this note as your starting point. When you finish it, continue to [[What-Is-a-Computer-Network]] for a precise definition, then follow the links in [[LEARNING-PLAN]] module by module. Return to the website story whenever a new concept feels disconnected — almost every topic in Modules 02 through 05 appears somewhere in those eight steps.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
