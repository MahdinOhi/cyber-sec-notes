---
title: Introduction to Network Services
aliases:
  - Network Services Overview
  - Services Introduction
tags:
  - networking
  - network-services
  - introduction
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Network Services

So far in this series you have learned what networks are, how the layered models organize communication, and how the major protocols behave. This module looks at the same ideas from a different angle: the services that people actually use. A protocol is a set of rules. A service is those rules packaged into something that runs on a machine, listens on an address, accepts configuration, and can be secured or misconfigured.

> [!info]+ Key idea
>
> A network service is a program running on a device that offers some useful function to other devices over a network. This module studies how services are deployed, addressed, discovered, configured, and secured, while the earlier modules explain the protocols the services rely on.

## What Is a Network Service

A network service is a running program (a process) that waits for requests from other machines and answers them. The machine offering the service is called the server; the machine asking for it is called the client. When you open a website, your browser is a client asking a web server for a page. When your laptop gets an IP address automatically, it is a client asking a DHCP server for one.

The word "service" matters because it shifts the focus from the abstract rules to the running system. A protocol note asks "what messages are exchanged and in what order?" A service note asks "where does this program run, what port does it listen on, how is it configured, who is allowed to use it, and what happens when it breaks?"

A service has several parts you can observe in a real network:

- A process (the software doing the work, such as a DNS server program).
- A listening address and port (where the process waits for requests, covered in [[Ports-and-Port-Numbers]] and [[TCP-and-UDP-Sockets]]).
- A transport protocol, usually [[TCP]] when reliability matters or [[UDP]] when speed and low overhead matter.
- A configuration (rules about who may connect, what data to serve, and where to forward requests).
- An operational state (running, healthy, overloaded, or failed).
- A security posture (authentication, encryption, access control, and logging).

## Service Versus Protocol

Beginners often use "service" and "protocol" as if they were the same thing. They are related but not identical.

A protocol is a formally defined set of rules for communication. It specifies message formats, fields, sequencing, and behavior. The Domain Name System protocol, described in [[DNS]], defines query and response message formats and how names are resolved. A protocol can exist as a document and as behavior in many different programs.

A service is a concrete instance of one or more protocols running somewhere. A company might run an internal DNS service on one server, a public DNS service on another, and a caching forwarder on a third. All three speak the same DNS protocol, but they are different services with different configurations, audiences, and risks.

> [!note]+ Why the distinction helps
>
> When you read [[DHCP]], you learn the DORA message exchange and the packet fields. When you read [[DHCP-Services]], you learn how to design address pools, place relay agents, and stop a rogue server. Both are necessary. Neither replaces the other. This module deliberately links back to the protocol notes instead of repeating them.

A single service can even combine several protocols. A web service typically uses [[HTTP]] or [[HTTPS]] for content, [[DNS]] to resolve its name, TLS for encryption, and often a proxy or load balancer in front. Understanding the protocols individually is what lets you understand the service as a whole.

## The Client-Server Service Model

Most network services follow the client-server model introduced in [[Client-Server-Architecture]]. The server process starts first and enters a listening state, waiting passively on a known address and port. The client starts later, creates a connection or sends a datagram to that address, and asks for something. The server processes the request and returns a response.

The sequence for a connection-oriented service such as a web service is:

1. The server binds (attaches) its process to an IP address and a port, then listens for incoming connections.
2. The client chooses a local (ephemeral) port and contacts the server's address and port. For TCP, the two sides perform a three-way handshake before exchanging data, as explained in [[TCP]].
3. The client sends a request describing what it wants.
4. The server sends a response, then either keeps the connection open for more requests or closes it.

This model explains why ports matter so much. A single server machine may run dozens of services at once. The transport layer uses the destination port to decide which process should receive an incoming request. That is the demultiplexing role of ports described in [[Ports-and-Port-Numbers]].

Some services use a different pattern. Peer-to-peer systems let each participant act as both client and server. Multicast services send one stream to many receivers. This module focuses on the client-server pattern because it dominates enterprise and internet services and is the foundation for the security ideas that follow.

## Common Services and Their Purposes

The table below lists services you will meet in this module and the earlier notes that explain their protocols.

| Service | Main purpose | Typical transport | Protocol note |
|---|---|---|---|
| DNS service | Resolve names to addresses and route mail | UDP 53, TCP 53 for large replies | [[DNS]] |
| DHCP service | Hand out IP addresses and network settings | UDP 67 and 68 | [[DHCP]] |
| Web service | Deliver web pages and applications | TCP 80, TCP 443 | [[HTTP]], [[HTTPS]] |
| Remote login service | Administrative command access | TCP 22 | [[SSH]] |
| Mail service | Send, receive, and store email | TCP 25, 465, 587, 993, 995 | [[SMTP]], [[POP3]], [[IMAP]] |
| File transfer service | Move files between machines | TCP 21, 22, 989, 990 | [[FTP]], [[SFTP]] |
| Network management service | Monitor and configure devices | UDP 161, 162 | [[SNMP]] |
| Time service | Synchronize device clocks | UDP 123 | [[NTP]] |

Notice that the same port can be associated with a service name for both TCP and UDP, but the two are separate. DNS uses UDP 53 for ordinary queries and TCP 53 when responses are large or when zone transfers happen. The port number alone does not tell you the whole story; the transport protocol is part of the identity of a service.

## How Clients Find Services

For a client to use a service, it must know two things: the address of the server and the port the service listens on. There are several ways it learns them.

- Fixed or well-known ports. Many standard services use ports agreed upon by convention and registered with IANA, the internet numbering authority. A browser assumes a web server listens on TCP 443 for HTTPS unless the URL says otherwise. These assignments are catalogued in [[Well-Known-Registered-and-Dynamic-Ports]].
- Local service files. Unix-like systems keep a text file at `/etc/services` that maps service names such as `http` or `ssh` to a port and transport protocol. Programs can look up a name and get the number.
- DNS SRV records. A DNS record type called SRV (service) can advertise the host and port for a named service, which lets administrators move a service to a different port without changing every client. This is a service-level use of the DNS protocol in [[DNS]].
- Service discovery protocols. Technologies such as mDNS (multicast DNS) and DNS-SD (DNS-based Service Discovery) let devices find printers and other services on a local network automatically.
- Configuration. Applications often ship with a default address and port that an administrator can override.

> [!warning]+ Default ports are convenience, not security
>
> Running a service on its default port makes it easy to find, for legitimate clients and for attackers. Port scanning tools check well-known ports first. Moving a service to a non-standard port reduces noise from automated scans but does not provide real security, because a determined scanner can find any open port. Real protection comes from access control, authentication, and encryption.

## Why Services Matter in Cybersecurity

Almost every attack chain involves a service. An attacker scans for open ports, identifies which services are running (a step called service enumeration or fingerprinting), and then looks for a weakness in that specific program or its configuration.

Defenders work from the same map. A firewall rule is written in terms of addresses and ports. A hardening checklist targets specific services. An incident response team reads service logs to reconstruct what happened. The catalogue in [[Common-Network-Service-Misconfigurations]] collects the mistakes that turn a normal service into an entry point.

The service view also explains why two machines running "the same protocol" can have very different risk. A DNS resolver that answers only internal clients is a useful tool. The same DNS software configured as an open resolver (a server that answers recursive queries from anyone on the internet) becomes a tool for amplified denial-of-service attacks. The protocol did not change; the deployment did.

## Map of This Module

The thirteen notes in this module build from addressing foundations to concrete services and then to failure modes.

| Note | What it covers |
|---|---|
| [[Introduction-to-Network-Services]] | This overview: services, protocols, and the module map. |
| [[Ports-and-Port-Numbers]] | What ports are and how they identify applications. |
| [[TCP-and-UDP-Sockets]] | How programs actually bind to ports and communicate. |
| [[Well-Known-Registered-and-Dynamic-Ports]] | The official port ranges and their behavior. |
| [[DNS-Services]] | Name resolution as a deployed service. |
| [[DHCP-Services]] | Automatic address assignment as a service. |
| [[Network-Address-Translation-Services]] | NAT and PAT on routers and firewalls. |
| [[Network-Time-Synchronization]] | Time distribution with NTP. |
| [[Proxy-Servers]] | Intermediaries that forward requests. |
| [[Forward-Proxy-vs-Reverse-Proxy]] | The two proxy orientations compared. |
| [[Load-Balancers]] | Distributing work across many servers. |
| [[VPN-Services]] | Encrypted tunnels over a public network. |
| [[Common-Network-Service-Misconfigurations]] | A practical catalogue of mistakes and fixes. |

The first four notes build the addressing foundation. The middle notes cover the common infrastructure services. The proxy, load balancer, and VPN notes cover services that sit in front of or between other systems. The final note brings everything together from a defensive point of view.

## Summary

A protocol is the rulebook; a service is the running program that follows it. Services listen on ports, accept configuration, and present a security surface. To understand an attack or design a defense, you must know both the protocol behavior from Modules 03 and 04 and the deployment behavior from this module. The next notes start with ports, the addressing mechanism that makes multiple services on one machine possible.

## References

- [RFC 6335: Internet Assigned Numbers Authority (IANA) Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335)
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 2782: A DNS RR for specifying the location of services (DNS SRV)](https://www.rfc-editor.org/rfc/rfc2782)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux man-pages: services(5) - service name database](https://man7.org/linux/man-pages/man5/services.5.html)
