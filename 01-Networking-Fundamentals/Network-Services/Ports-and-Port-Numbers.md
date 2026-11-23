---
title: Ports and Port Numbers
aliases:
  - Ports
  - Port Numbers
tags:
  - networking
  - network-services
  - transport
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Ports and Port Numbers

When a packet arrives at a computer, the network stack must decide which running program should receive it. The IP address identifies the machine, but the machine may be running a web server, a mail server, and a dozen other programs at once. Ports are the numbering system that makes this decision possible.

> [!info]+ Key idea
>
> A port is a 16-bit number used by [[TCP]] and [[UDP]] to identify a specific application or conversation on a device. The IP address gets a packet to the right machine; the port gets it to the right program.

## What a Port Is

A port is a logical (software) endpoint, not a physical connector. It is a number in the range 0 to 65535 that the transport layer places in the header of each segment or datagram. When your computer sends a web request, the packet carries a destination port of 443 so the receiving machine knows to hand it to its web server process.

Ports exist because of a problem called multiplexing. A single device has one (or a few) network addresses but many applications that want to communicate at the same time. Without ports, the operating system would have no reliable way to route an incoming packet to the correct program. Ports solve this by giving each conversation a label.

An everyday analogy helps. An IP address is like the street address of an apartment building. A port is like the apartment number. The postal service uses the street address to reach the building, and the apartment number to find the right resident. Many residents live at one address, just as many services can listen on one IP address.

## Ports Are 16-Bit Numbers

Both TCP and UDP store the source port and destination port as 16-bit fields. A 16-bit number can represent 2 to the power of 16 values, which is 65,536 values, numbered 0 through 65535. This is why port numbers never exceed 65535.

The port is carried inside the transport header. In [[TCP]], the header contains a 16-bit source port and a 16-bit destination port near the very start, followed by sequence numbers and control flags. In [[UDP]], the header is much smaller but still begins with the same two 16-bit port fields. The deep header layouts belong in the protocol notes; what matters here is that both protocols reserve these fields and use them the same way.

> [!note]+ Not every protocol uses ports
>
> Ports are a concept defined by TCP and UDP (and a few related transports such as SCTP). Protocols that operate below or beside them do not use ports. ARP, ICMP, IGMP, and IPv6 Neighbor Discovery have no port numbers, as noted in the learning plan. When someone says "the port for ping," they are speaking loosely: ping uses ICMP, which has no ports.

## How TCP and UDP Use Ports

Ports identify applications in two directions.

The destination port tells the receiving machine which service to deliver to. A server "listens" on a port. When a packet with destination port 443 arrives, the operating system looks for a process that has registered interest in that port and hands the data over.

The source port tells the receiving machine where to send the reply. A client picks a temporary local port for each outgoing conversation. When the reply comes back, it is addressed to that source port so the operating system can deliver it to the correct client program, even if several programs on the same machine are talking at once.

This is why a connection has two ports: one for each direction. [[TCP-and-UDP-Sockets]] explains how programs create these endpoints in code.

### The Socket Concept Preview

A socket is the software object that represents one end of a network conversation. It combines an IP address, a transport protocol, and a port. A server creates a socket bound to a port and listens; a client creates a socket and connects to a server. The full combination of addresses and ports that identifies a connection is called a tuple, and the details are covered in [[TCP-and-UDP-Sockets]].

For now, the key point is that a port by itself is only half of the picture. The same port number can be used on many different machines, and even on the same machine with different IP addresses or different transport protocols. Port 53 on a DNS server and port 53 on a DNS client mean different things.

### Port Ranges in Brief

The 65,536 possible port values are divided into three ranges, which are examined in detail in [[Well-Known-Registered-and-Dynamic-Ports]]:

- Well-known or system ports: 0 to 1023, reserved for standard services.
- Registered or user ports: 1024 to 49151, assigned to specific applications by IANA.
- Dynamic, private, or ephemeral ports: 49152 to 65535, used temporarily by clients.

These ranges come from RFC 6335, the current IANA procedures document.

## /etc/services and the IANA Registry

Two mechanisms connect human-readable service names to port numbers.

The IANA registry is the authoritative global list. IANA (the Internet Assigned Numbers Authority) maintains the Service Name and Transport Protocol Port Number Registry. When a new protocol needs a default port, its designers request an assignment, and IANA records the service name, port, and transport protocol. The registry is publicly searchable and is the source of truth for assignments.

The `/etc/services` file is a local copy of common mappings on Unix-like systems. It is plain text, with each line giving a service name, a port number, a transport protocol, and sometimes aliases and comments. Programs can call a function such as `getservbyname()` to convert a name like `http` into the number 80 without hard-coding it. On modern systems this file is mostly a convenience and a historical artifact; most applications use hard-coded defaults or configuration files instead.

A simplified excerpt looks like this:

```text
ssh   22/tcp   SSH Remote Login Protocol
http  80/tcp   WorldWideWeb HTTP
https 443/tcp  HTTP over TLS
domain 53/udp  Domain Name Server
domain 53/tcp  Domain Name Server
```

Each line has the service name, the port number and transport protocol separated by a slash, and a description. Notice that `domain` (DNS) appears twice, once for UDP and once for TCP. The registry treats a port number for TCP and the same number for UDP as distinct assignments, which is why a service can legitimately use both.

## Port Versus Protocol Confusion

Three common misunderstandings are worth clearing up.

> [!warning]+ Port numbers do not guarantee a service
>
> Seeing traffic on TCP port 443 usually means HTTPS, but port numbers are only a convention. An administrator can run any program on any port. Attackers deliberately run services on unexpected ports to avoid simple filters, and malware often uses common ports to blend in. Identifying a service reliably requires inspecting the actual protocol behavior, not just the port number. This is why port scanners report a "service guess" and why fingerprinting tools examine response details.

- A port is not a protocol. TCP and UDP are protocols; ports are numbers those protocols carry. Saying "port 80 protocol" is imprecise. The precise statement is "TCP port 80."
- The same number on TCP and UDP are not the same service. DNS uses both 53/tcp and 53/udp. NTP uses 123/udp. They are different transport endpoints that happen to share a number.
- A listening port is not the same as an open firewall rule. A service may listen locally while a firewall blocks outside access, or a firewall may forward a port to a different internal port. Planning requires checking both.

## Security Relevance

Ports are central to both attack and defense.

Port scanning is the practice of sending probe packets to a range of ports to learn which ones are open. Because well-known ports correspond to common services, a scan quickly reveals likely attack surfaces. Scanning your own lab systems is a legitimate learning activity; scanning systems you do not own or have permission to test is unlawful in most places and is out of scope for this vault.

Firewall rules are usually expressed in terms of ports. A rule might allow inbound TCP 443 to a web server while blocking everything else. Understanding the port ranges lets an administrator write precise rules and avoid accidentally exposing management services.

Ephemeral ports matter for stateful firewalls and NAT. A reply to an outbound connection must be allowed back in. Stateful devices track the ephemeral port chosen by the client and permit return traffic only for the duration of that conversation.

Service enumeration takes scanning further by sending protocol-specific probes and reading banners (the identification text some services return on connection). Banner leakage is a real finding and appears in [[Common-Network-Service-Misconfigurations]].

> [!tip]+ Defensive habit
>
> On any server you administer, regularly list listening ports and compare them against an approved inventory. Unexpected listeners are a common sign of misconfiguration or compromise. On Linux, `ss -tulpen` shows listening TCP and UDP sockets with the owning process; on Windows, `netstat -ano` or `Get-NetTCPConnection` serves a similar purpose.

## Summary

Ports are 16-bit numbers that TCP and UDP use to route data to the correct application. The destination port selects a service on the server; the source port lets replies find the right client. Port numbers are assigned through IANA and mirrored locally in `/etc/services`, but they are conventions rather than guarantees of identity. Because scanners and firewalls both operate on ports, understanding them is essential for security work. Next, [[TCP-and-UDP-Sockets]] shows how programs turn port numbers into working communication endpoints.

## References

- [RFC 6335: IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux man-pages: services(5) - service name database](https://man7.org/linux/man-pages/man5/services.5.html)
