---
title: What Is a Computer Network?
aliases:
  - Definition of a Computer Network
  - Nodes Links and Protocols
tags:
  - networking
  - fundamentals
  - definition
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# What Is a Computer Network?

> [!info]+ Key idea
>
> A computer network is two or more devices connected by a communication path that follow a shared set of rules so they can exchange data and share resources. The essential ingredients are nodes, links, and protocols.

The previous note, [[Introduction-to-Computer-Networking]], gave you the big picture. This note sharpens the definition and breaks it into its three ingredients. Performance characteristics and the physical parts are developed in [[Network-Characteristics-and-Components]].

## A precise definition

A computer network is a collection of independent computing devices, called nodes (any device that sends, receives, or forwards data), connected by communication links (the physical or wireless paths that carry data between nodes), that exchange information using an agreed set of rules called protocols (the formal conventions that define how data is formatted, addressed, transmitted, and received).

Three ideas are packed into that sentence, and each deserves attention:

- The devices are independent. Each node runs its own software and can function on its own. A network lets them cooperate, but it does not turn them into a single machine.
- There must be a path. Some medium — a cable, a fiber strand, or radio waves — must physically or wirelessly connect the nodes, directly or through intermediate devices.
- There must be shared rules. Without a common protocol, two devices connected by a cable would still not understand each other, just as two people speaking different languages cannot converse.

> [!note]+ Why the definition matters in security
>
> If a network is defined by nodes, links, and protocols, then attacks can target each part. An attacker can compromise a node (a infected host), tap or jam a link (sniffing or wireless interference), or abuse a protocol (forging responses). Defenses are organized the same way: host hardening, link encryption, and protocol validation.

## The purpose: communication and resource sharing

Networks exist for two main reasons.

Communication is the first purpose. People and applications exchange messages: email, web pages, voice calls, chat messages, and file transfers. Without networks, each of these would be limited to a single machine.

Resource sharing is the second purpose. A resource is anything valuable that one device can make available to others. Common shared resources include:

- Data and files, such as a shared document stored on a file server.
- Hardware, such as a shared printer that several computers send jobs to.
- Internet access, where one connection is shared by many devices through a router.
- Processing power and storage, such as a remote server running an application on behalf of many clients.

Sharing saves cost and effort. One printer, one internet connection, or one copy of a file can serve an entire office instead of requiring a separate one for each person.

## A simple two-host example

The smallest useful network is two computers connected directly. Imagine computer A and computer B, each with a network interface card (NIC — the hardware that connects a device to a network, also called a network adapter), joined by an Ethernet cable.

For A to send a message to B, several things must happen:

1. Each NIC needs a hardware address, called a MAC address (Media Access Control address), so the other can identify it on the local link.
2. Each computer needs an IP address (a numerical address used to identify a device on a network) so applications have a logical destination to aim at.
3. They must agree on a protocol for framing and sending the bits, such as Ethernet for the local link and IP for the logical addressing.
4. A sends a frame addressed to B's MAC address. B's NIC recognizes its own address, accepts the frame, and passes the data up to the correct application.

If both computers are on the same local network, no router is needed. If they are on different networks, the frame must go through an intermediate device such as a router, because a local link cannot reach beyond its own boundary. That boundary idea leads directly to the difference between a network and the internet.

```mermaid
flowchart LR
    A["Computer A<br/>IP: 192.168.1.10<br/>NIC / MAC address"] ---|"Ethernet cable<br/>(communication link)"| B["Computer B<br/>IP: 192.168.1.20<br/>NIC / MAC address"]
```

In this diagram the two boxes are nodes, the line between them is the link, and the shared Ethernet and IP rules are the protocols. These three pieces are present in every network, no matter how large.

## A network versus the internet

These two terms are often used loosely, but they mean different things.

A network is any connected group of devices, large or small. Two computers joined by a cable form a network. A home Wi-Fi network, an office network, and a university campus network are all networks.

The internet (with a lowercase "i" historically, from "internetwork") is the specific global network of networks that uses the TCP/IP protocol suite and is publicly reachable. It is a network of networks because it is formed by connecting countless separate networks through routers. The word "internet" as a generic idea means any collection of interconnected networks, which is why you may also see it written with a small "i" in careful technical writing.

| Aspect | A network | The internet |
|---|---|---|
| Scope | Any size, from two devices to thousands. | The entire public, global system of interconnected networks. |
| Ownership | Owned by one person or organization. | No single owner; built from many independently operated networks. |
| Addressing | May use private or public addresses. | Uses globally unique public IP addresses. |
| Example | Your home Wi-Fi network. | The worldwide web of networks you reach through your internet service provider. |

An intranet is a private network that uses internet-like technologies but is restricted to one organization. It is worth knowing the term because it appears often in security policy.

> [!warning]+ Terminology trap
>
> The internet is not the same thing as the web. The web (World Wide Web) is a service that runs on top of the internet using HTTP and HTTPS. Email, DNS, and file transfer are other services that also run on the internet. Confusing the internet with the web causes mistakes when reading logs and configuring firewalls.

## Where this leads

You now have a working definition. The next note, [[Network-Characteristics-and-Components]], names the qualities that make one network better than another and lists the parts that make up a network. From there you will classify networks by size in [[Types-of-Networks]] and study their shapes in [[Network-Topologies]].

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [IEEE 802.3-2018: IEEE Standard for Ethernet](https://standards.ieee.org/standard/802_3-2018.html)
