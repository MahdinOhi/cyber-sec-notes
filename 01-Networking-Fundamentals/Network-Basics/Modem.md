---
title: Modem
aliases:
  - Modulator Demodulator
  - Access Modem
tags:
  - networking
  - devices
  - wan
  - physical-layer
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Modem

> [!info]+ Key idea
>
> A modem converts digital data from your equipment into a signal suitable for a communication line, and converts incoming signals back into digital data. Its name comes from MOdulate and DEModulate. It is the device that connects a local network to a service provider's line.

[[Network-Devices]] described the modem as a layer-1-and-2 device. This note explains modulation, the main broadband types, how a modem differs from a router, and the security considerations around management. The router that usually sits behind it is covered in [[Router]], and the combined home device in [[Gateway]].

## Modulation and demodulation

Digital devices — computers, phones, routers — represent information as discrete bits. Many communication lines, especially older ones, were designed to carry continuous analogue signals, such as the human voice on a telephone line. A modem bridges this gap.

Modulation is the process of varying a carrier signal so that it represents digital data. By changing properties of the signal such as its amplitude (strength), frequency, or phase (the timing of the wave), a modem can encode 1s and 0s onto the line. Demodulation is the reverse process: reading the received signal and recovering the original bits. A modem does both, which is why the name combines the two words.

Modern broadband modems use far more sophisticated schemes than early ones, often combining many bits per signal change to achieve high data rates. But the principle is the same: adapt data to the medium, and read it back at the other end.

## Main modem types

Dial-up modems were once the standard way to connect a home computer to the internet. They converted digital data into audio tones that travelled over an ordinary telephone line, at speeds measured in tens of kilobits per second. Dial-up is obsolete but historically important because it introduced many people to networking.

DSL modems (Digital Subscriber Line) carry digital data over the copper telephone line to the provider's exchange. They use frequencies above the voice band so phone calls and data can coexist. Speeds are typically in the megabits per second. The subscriber gets a DSL modem or a combined device.

Cable modems carry data over the same coaxial cable used for television. They share the cable network with neighbours in a segment, which historically meant that upstream and downstream capacity was shared — a design point with both performance and privacy implications.

Fibre modems and ONTs. In fibre-to-the-home service, the optical network terminal (ONT) converts between optical signals on the fibre and electrical signals on the customer's Ethernet cable. People often call it a "fibre modem" even though it is technically an optical terminal rather than a traditional modulator. The distinction is worth knowing when reading provider documentation.

Cellular modems. A cellular router or modem uses the mobile network (4G LTE or 5G) to provide data connectivity, common in remote sites, vehicles, and backup links.

## How a modem differs from a router

These two devices are often confused because home internet boxes combine both. Their jobs are different.

| Aspect | Modem | Router |
|---|---|---|
| Main job | Convert between digital data and line signals | Forward packets between IP networks |
| OSI layer | Mostly layer 1, with layer-2 framing | Layer 3 |
| Reads IP addresses? | No | Yes |
| Connects to | Service provider line and one local device | LAN devices and the modem or WAN |
| Provides NAT, DHCP, firewall? | No (in its pure form) | Yes, typically |

A simple way to remember it: the modem gets you connected to the provider; the router lets multiple devices share that connection and manages the traffic. A residential gateway from an ISP is both devices in one enclosure.

## Security and management considerations

Modems are part of the network edge and deserve security attention even though they are often overlooked.

Management interfaces. Many modems expose a web-based administration page. Default or weak credentials are a serious risk: an attacker who reaches it can change DNS settings, enable port forwarding, or widen access. Change default passwords and restrict management access where possible.

Firmware. Modems run firmware that can contain vulnerabilities. Providers often push updates automatically, but user-owned devices may need manual updates. Known modem vulnerabilities have been used to redirect traffic or form botnets.

DNS and configuration hijacking. A compromised modem can redirect your DNS queries to attacker-controlled servers, a technique used for phishing and ad fraud. WPA3 and DNS-over-HTTPS are methods that help protect parts of this chain, but the modem remains a trusted device on the local network.

Shared medium concerns. Cable modem segments historically shared bandwidth with neighbours. While providers now use encryption on the cable link, the principle is a reminder that the "last mile" is not always a private, dedicated path.

Bridge mode. When a separate router is used, putting the modem in bridge mode removes its routing and NAT functions. This reduces the number of devices that need hardening and avoids double NAT, but it means the router becomes the single edge device that must be secured properly.

> [!note]+ Operational habit
>
> When troubleshooting an internet outage, determine whether the problem is the modem (no signal or sync with the provider) or the router (local devices cannot reach the gateway). Separate devices make this easy; combined residential gateways blur it, which is one reason professionals still think in terms of the distinct functions.

## Where this leads

Compare with [[Router]] and [[Gateway]], and see how the modem fits into the home network in [[Types-of-Networks]]. [[Bandwidth-Throughput-Latency-and-Jitter]] explains the speed figures that providers advertise and why real throughput is often lower.

## References

- [ITU-T G.992.1: Asymmetric digital subscriber line (ADSL) transceivers](https://www.itu.int/rec/T-REC-G.992.1)
- [ITU-T G.984.1: Gigabit-capable passive optical networks (GPON): General characteristics](https://www.itu.int/rec/T-REC-G.984.1)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
