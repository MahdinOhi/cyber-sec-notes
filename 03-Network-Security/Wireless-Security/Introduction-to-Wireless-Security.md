---
title: Introduction to Wireless Security
aliases:
  - Wireless Security Overview
  - Wi-Fi Security Introduction
tags:
  - network-security
  - wireless
  - security
  - introduction
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Wireless Security

> [!info]+ Key idea
>
> Wireless security is the practice of protecting data sent through a wireless local area network (WLAN, a network that uses radio waves instead of cables) from eavesdropping, tampering, and unauthorised access. Because the radio medium can be received by anyone in range, wireless networks need encryption and authentication at the link layer, not just at the application layer.

> [!warning]+ Authorised use only
>
> Every command, capture, and example in this module assumes you are working with your own access point, a prepared packet capture, or an isolated lab you control. Never scan, capture from, deauthenticate, or attempt to join a nearby or public wireless network. Radio signals cross property boundaries, so a "harmless" test against an AP you do not own is still unlawful interception in most jurisdictions.

---

## 1. Why wireless changes the security problem

In a wired Ethernet network, an attacker normally needs physical access to a cable or a switch port to observe traffic. In a wireless network, the "cable" is the air. Radio waves travel in all directions and pass through walls to some degree. A person sitting in a car outside a building can often receive the same frames as a person inside. This creates three consequences that shape every wireless security design.

First, passive capture is trivial. A wireless network interface card (NIC, the hardware that sends and receives network frames) in monitor mode (a mode that captures all frames on a channel without associating) can record every frame an access point transmits. There is no need to tap a wire. This means confidentiality (the property that only authorised parties can read data) must be provided by cryptography, because physical separation cannot provide it.

Second, injection is possible. A device in range can transmit frames that look as though they came from another device, because the source MAC address (a 48-bit hardware address that identifies a network interface) in a frame is just a field that can be copied. There is no physical "line" to stop an injected frame reaching the intended receiver. This enables attacks such as deauthentication (forged frames that disconnect a client), which are discussed in later modules.

Third, the link is shared and half-duplex. Before a device transmits, it listens to see whether the channel is busy. This medium is shared by everyone nearby, so a single attacker can jam it or flood it with frames. Availability (the property that systems remain accessible to legitimate users) is therefore a first-class wireless concern, not an afterthought.

> [!note]+ The medium is not the same as the network
>
> "Wireless" only describes the last hop from a device to an access point (AP, a device that bridges wireless clients onto a wired network). Once a frame reaches the AP, it usually travels over ordinary Ethernet and IP networks. Wireless security protects the radio link; end-to-end security such as [[TLS]] is still needed for the application data.

---

## 2. A short history of Wi-Fi security

Understanding the history explains why current recommendations look the way they do.

- 1997: The original IEEE 802.11 standard defined Wired Equivalent Privacy (WEP). Its goal was to give wireless users "privacy equivalent to a wired LAN". WEP used the RC4 stream cipher with a 24-bit initialisation vector (IV, a value used to randomise encryption). It was broken in a series of published attacks from 2000 onward and is now obsolete.
- 2003: The Wi-Fi Alliance (the industry body that certifies Wi-Fi products) introduced Wi-Fi Protected Access (WPA) as an interim measure while the IEEE finished a permanent fix. WPA used the Temporal Key Integrity Protocol (TKIP) on top of RC4 so that old hardware could be upgraded in software.
- 2004: IEEE 802.11i was ratified. It defined a Robust Security Network (RSN, a network that only allows associations protected by the 4-Way Handshake and modern ciphers) with the AES-based CCMP cipher and the 4-Way Handshake. The Wi-Fi Alliance branded the interoperable version WPA2.
- 2009: IEEE 802.11w added Protected Management Frames (PMF), which authenticate certain management frames such as deauthentication, closing a major gap in 802.11i.
- 2018: The Wi-Fi Alliance released WPA3, based on IEEE 802.11ai-ish mechanisms and the Simultaneous Authentication of Equals (SAE) handshake. WPA3-Personal replaces the pre-shared key handshake with SAE, which resists offline dictionary attacks. WPA3-Enterprise adds a 192-bit security mode.
- 2018 to present: Opportunistic Wireless Encryption (OWE, standardised as RFC 8110) provides encryption without authentication for open networks, and WPA3 is gradually becoming mandatory in new certifications.

This history matters because many deployments still contain legacy equipment. An AP configured in "WPA/WPA2 mixed mode" accepts both WPA and WPA2 clients, which means an attacker can force the use of the weaker protocol. Current guidance is to use WPA2-AES or WPA3 only, with PMF enabled.

---

## 3. The security services Wi-Fi must provide

A wireless network needs the same three services as any secure network, but must implement them over an untrusted medium.

- Authentication: proving that a device or user is who it claims to be. In personal mode this is done with a shared password; in enterprise mode it is done with 802.1X and a central authentication server.
- Confidentiality: keeping the content of frames secret from others in range. This is provided by a cipher such as AES-CCMP or AES-GCMP.
- Integrity: detecting any change to a frame in transit. A cryptographic integrity check value (ICV or MIC, a short code computed over the frame with a secret key) detects tampering.

Wi-Fi adds a fourth service that wired networks often take for granted: replay protection. Because anyone can record and retransmit frames, protocols include a packet number (PN) or replay counter so that captured frames cannot be replayed later. TKIP, CCMP, and GCMP all use a 48-bit sequence number for this purpose.

> [!important]+ Authentication and encryption are separate
>
> A network can be encrypted without being authenticated. OWE and a public shared PSK both encrypt the air link, but neither proves that the AP belongs to the organisation you think it does. An "evil twin" (a rogue AP that imitates a legitimate SSID) can still intercept traffic. Mutual authentication, where both sides prove their identity, is what enterprise 802.1X with certificates provides.

---

## 4. Where this module fits

This module is organised into two sections. Section A builds the vocabulary of 802.11: architecture, components, SSIDs and BSSIDs, channels, frequency bands, authentication, association, and management frames. Section B explains the security protocols in detail: WEP, WPA, WPA2, WPA3, their personal and enterprise variants, 802.1X, EAP, RADIUS, PMF, and OWE.

Later modules cover attacks and defences. Those notes assume you understand the protocol behaviour described here. For example, [[Deauthentication-Attacks]] only makes sense once you know that 802.11 management frames are normally unauthenticated, and [[Wireless-Password-Attacks]] only makes sense once you understand the four-way handshake and the offline dictionary problem.

The recommended reading order within this section is: architecture and components first, then identifiers and radio bands, then authentication and association, then the protocol notes in Section B.

---

## 5. A first look at the air: your own lab

Before reading about frames in the abstract, it helps to see the tools that observe them. The commands below must only be run against a wireless interface you own, connected to your own AP.

The `iw` tool is the modern Linux utility for configuring wireless interfaces. It replaced the older `iwconfig` and part of `iwlist`.

```bash
# Purpose: list wireless interfaces and their capabilities
# Syntax: iw dev
# Requires: the 'iw' package; no special privileges to list
iw dev

# Purpose: show detailed capability information for the radio (bands, channels, cipher support)
iw list

# Purpose: show the AP your interface is currently associated with, signal strength, and data rates
iw dev wlan0 link
```

`iw dev` prints each wireless interface, its type (for example `managed` or `monitor`), its MAC address, and the SSID it is connected to if any. `iw list` prints a long capability list including supported frequency bands, channel widths, and authentication key management (AKM) suites such as `WPA-PSK` or `SAE`. This is the fastest way to confirm whether your own hardware and driver support WPA3.

`iwlist` is an older tool from the deprecated `wireless-tools` package. It still appears in many tutorials:

```bash
# Deprecated: iwlist scan is superseded by 'iw dev wlan0 scan'
iwlist wlan0 scan
```

Use `iw dev wlan0 scan` instead. Both commands passively listen for beacon and probe response frames; they do not attack anything. Nevertheless, scanning reports every AP in range, so treat the output as sensitive and do not use it to map networks you do not administer.

To capture frames with `tcpdump`, the interface normally needs monitor mode. Monitor mode is a receive mode that captures all frames on a channel, including management frames, without associating with an AP.

```bash
# Warning: changing interface mode briefly disconnects the interface from its AP.
# Run only on a dedicated lab interface.
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up

# Capture only management frames on your own lab channel (here channel 6)
sudo tcpdump -i wlan0 -s 0 -w /tmp/lab-mgmt.pcap type mgt
```

The capture filter `type mgt` selects 802.11 management frames (beacons, probe requests, authentication, association, and so on). To stop the capture press Ctrl-C. Restore managed mode afterwards with `sudo ip link set wlan0 down; sudo iw dev wlan0 set type managed; sudo ip link set wlan0 up`. Wireshark display filters such as `wlan.fc.type==0` select the same class of frames after capture; these are explained in [[Wireless-Management-Frames]] and [[Wireshark-for-Wireless]].

> [!tip]+ Capture your own AP only
>
> If you cannot put an interface into monitor mode (some drivers cannot), use a prepared packet capture supplied by your instructor instead. Do not borrow a neighbour's traffic. A prepared capture gives you the same learning outcome with no legal risk.

---

## 6. Security limitations and common mistakes

Several ideas are repeated so often in casual advice that they need correcting.

- Hiding the SSID is not security. The SSID appears in probe requests and association frames even when beacon frames omit it. Relying on a hidden SSID confuses legitimate users but does not stop a passive listener.
- MAC address filtering is not security. A MAC address is a field in a frame and can be copied. An attacker can observe an allowed client's MAC address and change their own interface to match.
- Disabling DHCP or using a non-routable address range is not security. It only changes how a client gets an address, not whether frames can be intercepted or injected.
- WPA with TKIP is not equivalent to WPA2 with AES. TKIP has known structural weaknesses and is deprecated. If a device only supports WPA or TKIP, replace it rather than weakening the network to accommodate it.
- Encryption does not equal authentication. An open network using OWE or a shared public PSK protects against passive sniffing but not against an active impersonation attack.

Recommended baseline for a new lab or small network: WPA2-Personal with AES-CCMP, or WPA3-Personal where all clients support it; PMF enabled (required under WPA3); a long random passphrase; WPS disabled; and a separate guest network with client isolation. Enterprise environments should add 802.1X with EAP-TLS and a RADIUS server, as described in [[Enterprise-Wi-Fi-Authentication]].

---

## 7. Summary

Wireless security exists because the radio medium is open to reception and injection by anyone in range. The answer is link-layer cryptography: authentication to prove identity, encryption to provide confidentiality, integrity checks to detect tampering, and replay counters to detect retransmission. The history from WEP to WPA3 is a sequence of responses to discovered weaknesses. The following notes explain each piece of the architecture and each protocol in the depth needed to configure and defend it safely.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110) — D. Harkins and W. Kumari, IETF, March 2017. Accessed 2026-11-23.
- [Wi-Fi Alliance security overview](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [iw - Linux wireless configuration utility](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
