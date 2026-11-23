---
title: Access Point
aliases:
  - Wireless Access Point
  - Wi-Fi AP
tags:
  - networking
  - devices
  - wireless
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Access Point

> [!info]+ Key idea
>
> A wireless access point (AP) connects Wi-Fi clients to a wired network by bridging the wireless medium onto the LAN. It broadcasts a network name, manages client association, and enforces wireless security.

[[Network-Devices]] described the access point as a layer-1-and-2 bridging device. This note explains what makes wireless different from wired, how clients find and join an AP, the roles of SSIDs and channels, controller-based versus autonomous APs, and the security issues around wireless. For the broader category of wireless LANs, see [[Types-of-Networks]].

## What an access point is

An access point is a device that lets wireless clients join a wired network. It has a radio interface that communicates with Wi-Fi devices and usually a wired Ethernet interface that connects to a switch. At its heart, an AP is a bridge: it forwards frames between the wireless side and the wired side based on MAC addresses, which makes it a layer-2 device (with layer-1 radio functions).

An AP is not the same as a router. A plain access point only extends the existing LAN; it does not route between networks, provide NAT, or hand out addresses. The home "wireless router" is a router, switch, firewall, and access point in one enclosure. Enterprise networks usually keep these functions in separate devices.

## Wireless versus wired

Wired Ethernet and Wi-Fi (IEEE 802.11) differ in ways that affect design and security:

- The medium is shared. Radio waves travel through the air and can be picked up by anyone within range. Unlike a switched Ethernet port, the air cannot be physically confined to one user. Encryption is therefore essential.
- Half-duplex operation. A traditional Wi-Fi channel lets a device transmit or receive, but not both at the same time on the same channel, because a radio cannot easily listen while transmitting on the same frequency. This is a form of half-duplex communication, discussed in [[Full-Duplex-Half-Duplex-and-Simplex]].
- Contention-based access. Wi-Fi uses CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance) rather than the collision detection used by wired Ethernet. Devices listen before transmitting and use acknowledgements, because they cannot detect collisions the way wired NICs can.
- Variable conditions. Signal strength, interference from other devices, walls, and distance all affect performance. Throughput fluctuates far more than on a wired link.

## SSID and BSSID

An SSID (Service Set Identifier) is the human-readable name of a wireless network, such as "Office-WiFi." It is broadcast in beacon frames so clients can discover the network. An SSID is essentially a label, not a security feature — hiding it does not provide meaningful protection.

A BSSID (Basic Service Set Identifier) is the unique identifier of a particular access point's radio, and it is the MAC address of that radio interface. When several APs in a network use the same SSID to support roaming, each still has its own BSSID. Clients use the BSSID to distinguish one AP from another.

## Channels and association

Wi-Fi operates in frequency bands, chiefly 2.4 GHz and 5 GHz, with 6 GHz used by newer Wi-Fi generations. Each band is divided into channels — specific frequency ranges a network can use. In the crowded 2.4 GHz band, channels 1, 6, and 11 are the standard non-overlapping choices. Choosing channels carefully reduces interference between nearby APs.

Joining a network happens in stages:

1. Discovery. The AP sends beacon frames containing the SSID and capabilities. A client can also send probe requests to ask which networks are nearby.
2. Authentication and association. The client and AP exchange authentication frames, then the client sends an association request. The AP replies with an association response. In a secured network, this is accompanied by the WPA handshake that establishes encryption keys.
3. Data transfer. Once associated, the client can send frames through the AP to the wired network. The AP translates between the wireless frame format and Ethernet.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Access Point
    C->>A: Beacon received (SSID, capabilities)
    C->>A: Authentication request
    A->>C: Authentication response
    C->>A: Association request
    A->>C: Association response
    C->>A: WPA handshake (key establishment)
    C->>A: Data frames via AP to wired LAN
```

The diagram shows that discovery and association come first, and encryption keys are established before ordinary data flows.

## Autonomous and controller-based APs

Autonomous (or "fat") APs are self-contained. Each one runs its own configuration, security settings, and management interface. This is simple for a small number of APs but becomes painful to manage at scale.

Controller-based (or "lightweight") APs are managed centrally by a wireless LAN controller. The APs handle the radio functions while the controller pushes configuration, manages roaming, and coordinates channel and power settings. Protocols such as CAPWAP (Control And Provisioning of Wireless Access Points) carry the management traffic. Large campus and enterprise deployments use this model because it centralizes policy and monitoring. Some modern systems use a cloud-based controller, sometimes called cloud-managed Wi-Fi.

## Wireless security

Because anyone within range can listen, wireless security depends on encryption and authentication.

WPA2 (Wi-Fi Protected Access 2) is based on the IEEE 802.11i standard and uses AES (Advanced Encryption Standard) for encryption. In its common personal form (WPA2-Personal or WPA2-PSK), all users share a pre-shared key (a password). In enterprise form (WPA2-Enterprise), each user authenticates individually through a RADIUS server.

WPA3 is the newer certification. WPA3-Personal replaces the shared-password handshake with SAE (Simultaneous Authentication of Equals), which is resistant to offline dictionary attacks and protects forward secrecy. WPA3-Enterprise offers stronger 192-bit cryptographic suites for high-security environments. Older WPA and WEP (Wired Equivalent Privacy) are insecure and should not be used. Transition modes that allow both WPA2 and WPA3 exist but can weaken security if poorly configured.

Rogue access points are unauthorized APs connected to a network or impersonating a legitimate one. A rogue AP can be planted by an attacker or created innocently by an employee plugging in a wireless router. An "evil twin" is a rogue AP that copies a legitimate SSID to trick clients into connecting. Defenses include wireless intrusion detection, 802.1X port-based authentication, and monitoring for unexpected BSSIDs.

Other risks include deauthentication attacks (forged frames that knock clients offline), weak guest-network isolation, and AP management pages left with default credentials. Segmenting guest Wi-Fi from internal resources with VLANs is a standard mitigation; see [[VLAN-Fundamentals]].

## Where this leads

Compare the AP with [[Switch]] and [[Router]] in [[Network-Devices]]. The shared-medium and half-duplex ideas connect to [[Full-Duplex-Half-Duplex-and-Simplex]] and [[Bandwidth-Throughput-Latency-and-Jitter]]. The categories of wireless network are listed in [[Types-of-Networks]].

## References

- [IEEE 802.11-2020: IEEE Standard for Information Technology — Wireless LAN Medium Access Control and Physical Layer Specifications](https://standards.ieee.org/standard/802_11-2020.html)
- [IEEE 802.11i-2004: IEEE Standard for Information Technology — Medium Access Control Security Enhancements](https://standards.ieee.org/standard/802_11i-2004.html)
- [Wi-Fi Alliance: Wi-Fi CERTIFIED WPA3](https://www.wi-fi.org/discover-wi-fi/security)
- [RFC 5415: Control And Provisioning of Wireless Access Points (CAPWAP) Protocol Specification](https://www.rfc-editor.org/rfc/rfc5415)
