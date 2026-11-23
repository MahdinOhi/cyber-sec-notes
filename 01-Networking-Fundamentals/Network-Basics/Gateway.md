---
title: Gateway
aliases:
  - Default Gateway
  - Network Gateway
tags:
  - networking
  - devices
  - routing
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Gateway

> [!info]+ Key idea
>
> A gateway is a device that connects two systems that use different protocols or different networks. In its most common meaning, the default gateway is the router a host sends traffic to when the destination is outside its own local network.

[[Network-Devices]] introduced the gateway as a layer-3-and-above concept. This note explains the precise meaning of "gateway," the everyday meaning of "default gateway," protocol-translation gateways, the residential gateway box in your home, and why gateways matter for security. The host-configuration view is in [[Default-Gateway]].

## Gateway: the general meaning

In the broadest sense, a gateway is a device or program that connects two things that would not otherwise interoperate. It sits between two systems and translates or forwards between them. The term is deliberately general and appears at several layers.

At the network layer, a gateway connects two different IP networks. In this sense it is effectively a [[Router]]. Historically, the word "gateway" was the original term for what we now call a router, and you still see it in phrases such as "default gateway."

At higher layers, a gateway can translate between different protocols or data formats. Examples include:

- An email gateway that converts messages between two mail systems.
- An SMS gateway that lets applications send text messages through a mobile network.
- An IoT (Internet of Things) gateway that collects data from devices using a short-range protocol such as Zigbee or Bluetooth and forwards it to the internet using IP.
- An API gateway that sits in front of web services, handling authentication, routing, and protocol translation for client applications.

The common thread is translation or passage between different environments. This is why an application-layer gateway is said to operate at layer 7 (the application layer) of the OSI model, while a default gateway operates primarily at layer 3.

## Default gateway: the everyday meaning

For a host on an IP network, the default gateway is the device it sends packets to when the destination is not on its own local network. When your computer wants to reach a website, it checks the destination IP address against its own subnet. If the address is local, the computer communicates directly on the LAN. If the address is remote, the computer hands the packet to the default gateway, which is usually a router.

The host knows the default gateway by its IP address, typically configured automatically by DHCP (Dynamic Host Configuration Protocol). To deliver the frame to the gateway, the host resolves the gateway's IP address to a MAC address using ARP (Address Resolution Protocol). The packet then reaches the router, which forwards it toward its destination using the process described in [[Router]].

> [!important]+ Default gateway versus router
>
> Every default gateway is a router (or a device doing routing), but not every router is a default gateway for every host. "Router" names the device and its function; "default gateway" names the role a particular router plays for a particular host — its chosen exit toward other networks.

## Residential gateway

In home networking, the device provided by an internet service provider is often called a residential gateway. Despite the name, it is usually a single box combining several functions:

- a modem, to convert the provider's signal into digital data (see [[Modem]]);
- a router, to forward between the home LAN and the internet;
- a switch, with several Ethernet ports;
- a wireless [[Access-Point]];
- a DHCP server, to hand out addresses to home devices;
- a firewall and NAT (Network Address Translation), to share one public address among many devices.

Understanding that these are separate logical functions helps when troubleshooting or securing a home network. Enabling "bridge mode" on a residential gateway turns off its routing functions so it acts only as a modem, letting a separate router take over.

## Security relevance

Gateways are security-critical because they are gates. Traffic crossing a network boundary usually passes through them, which makes them ideal places to enforce policy and also attractive targets for attackers.

- The default gateway is a common point of failure. If it goes down, no host on the LAN can reach external networks.
- Gateway spoofing attacks are a classic local-network threat. An attacker who claims to be the gateway — for example, by forging ARP replies — can redirect other hosts' traffic through their machine and intercept or modify it. Defenses include dynamic ARP inspection and, on modern networks, encryption such as TLS that protects data even if the path is redirected.
- A misconfigured gateway or NAT rule can expose internal services to the internet unintentionally.
- Application-layer gateways handle sensitive data and authentication, so they need strong access control, logging, and patching.
- Gateway logs are valuable evidence during an investigation because they record traffic entering and leaving a network.

Defensive practice places firewalls at gateways, restricts management access to trusted hosts, uses authenticated and encrypted protocols, and monitors for changes in gateway behavior. These themes recur throughout the network-security and penetration-testing domains.

## Where this leads

Read [[Default-Gateway]] for the host-side configuration details and [[Router]] for the forwarding device itself. The gateway role is mentioned again in [[Introduction-to-Computer-Networking]] in the website story, where the host needs one to leave its local network.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
