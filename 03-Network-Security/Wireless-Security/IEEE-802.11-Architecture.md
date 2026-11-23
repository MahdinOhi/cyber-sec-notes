---
title: IEEE 802.11 Architecture
aliases:
  - 802.11 Architecture
  - WLAN Architecture
tags:
  - network-security
  - wireless
  - ieee-80211
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IEEE 802.11 Architecture

> [!info]+ Key idea
>
> IEEE 802.11 defines a wireless local area network built from stations, access points, basic service sets, and a distribution system. Understanding these building blocks is a prerequisite for understanding how authentication, association, roaming, and wireless attacks work.

---

## 1. What the standard defines

IEEE 802.11 is the family of standards for wireless local area networks (WLANs). It specifies the physical layer (PHY, the radio signalling: frequencies, modulation, and data rates) and the medium access control layer (MAC, the rules for sharing the radio medium and formatting frames). These two layers correspond to the bottom two layers of the [[OSI-Model]]: physical and data link.

The original standard was published in 1997. It has been amended many times: 802.11a and 802.11b (1999), 802.11g (2003), 802.11i (2004, security), 802.11n (2009, Wi-Fi 4), 802.11ac (2013, Wi-Fi 5), 802.11ax (2021, Wi-Fi 6), and 802.11be (Wi-Fi 7). The current consolidated document is IEEE Std 802.11-2020 with later amendments. When a note says "the standard", it means this consolidated specification.

802.11 does not define how a wireless frame travels across the internet. Above the MAC layer, a client uses ordinary [[IP]] and [[TCP]] exactly as it would on Ethernet. To the IP layer, a Wi-Fi link looks like another link-layer network.

---

## 2. The building blocks

The standard defines a small set of components. Learning their exact names matters because the security protocols refer to them.

- Station (STA): any device with an 802.11 interface. A laptop, phone, or printer with Wi-Fi is a STA. In enterprise security the STA running the authentication software is called the supplicant.
- Access Point (AP): a STA that additionally provides access to the distribution system by bridging the wireless medium to a wired network. The AP broadcasts beacons and coordinates a basic service set.
- Basic Service Set (BSS): the set of STAs associated with one AP. The BSS is identified by a BSSID, which is normally the AP's radio MAC address. A BSS is the fundamental building block.
- Independent Basic Service Set (IBSS): an ad-hoc network where STAs communicate directly without an AP. IBSS has no central bridge and no AP-enforced security; it is rarely used in modern enterprise networks.
- Distribution System (DS): the wired (or wireless) network that connects APs together. In a typical office it is an Ethernet network with switches. The DS lets a client associated with one AP reach a server connected to another AP.
- Extended Service Set (ESS): a set of BSSs connected by a DS and configured with the same SSID. An ESS presents one logical network to users and supports roaming.
- Portal: the point where the DS connects to another network, typically a router providing access to the internet.

> [!note]+ BSSID versus SSID
>
> The SSID (Service Set Identifier) is a human-readable network name. The BSSID (Basic Service Set Identifier) uniquely identifies one radio. An ESS has one SSID but many BSSIDs, one per AP. [[SSID-and-BSSID]] explains both in detail.

---

## 3. Architecture diagram

```mermaid
flowchart TB
    CLIENT1["STA 1 - laptop"]
    CLIENT2["STA 2 - phone"]
    AP1["AP 1 - BSSID 00:11:22:33:44:01"]
    AP2["AP 2 - BSSID 00:11:22:33:44:02"]
    DS["Distribution System - Ethernet switches"]
    PORTAL["Portal - router to internet"]
    RADIUS["RADIUS server - authentication"]

    CLIENT1 -->|"802.11 radio link"| AP1
    CLIENT2 -->|"802.11 radio link"| AP1
    AP1 -->|"wired uplink"| DS
    AP2 -->|"wired uplink"| DS
    DS --> PORTAL
    AP1 -.->|"EAP over RADIUS"| RADIUS
    AP2 -.->|"EAP over RADIUS"| RADIUS
```

In this diagram, STA 1 and STA 2 form one BSS with AP 1. AP 1 and AP 2 are connected by the distribution system and share the SSID "Office-WiFi", so together they form an ESS. When STA 1 moves away from AP 1 and associates with AP 2, it roams within the ESS. Its IP address can remain the same because the DS is a single layer-2 network. The dotted lines show a separate path used in enterprise security: the APs forward authentication messages to a central RADIUS server (described in [[RADIUS]]).

---

## 4. Protocol layers and frame types

The 802.11 MAC defines three frame types, identified by a 2-bit Type field in the Frame Control field.

- Management frames (type 00): used to discover networks and manage associations. Subtypes include Beacon, Probe Request, Probe Response, Association Request, Association Response, Reassociation Request, Reassociation Response, Authentication, Deauthentication, Disassociation, and Action. Management frames are normally unauthenticated, which is why deauthentication attacks work. [[Wireless-Management-Frames]] covers them in detail.
- Control frames (type 01): used to manage access to the medium and acknowledge frames. Subtypes include Request to Send (RTS), Clear to Send (CTS), Acknowledgement (ACK), and PS-Poll.
- Data frames (type 10): carry upper-layer payloads such as IP packets. A subtype called QoS Data carries quality-of-service information for traffic prioritisation.

A fourth type, Extension (11), was added for newer features such as control frame extension.

The 802.11 MAC uses Carrier Sense Multiple Access with Collision Avoidance (CSMA/CA). Before transmitting, a STA listens for energy on the channel. If the channel is busy it waits a random backoff period. Because a radio cannot reliably detect a collision while transmitting, the receiver sends an ACK frame to confirm successful delivery. If no ACK arrives, the sender retransmits. This is different from the collision detection used by wired Ethernet, and it explains why wireless performance degrades sharply under load.

---

## 5. The 802.11 state machine

A client progresses through three states before it can send data. This sequence is fundamental to understanding both normal operation and attacks.

```mermaid
stateDiagram-v2
    [*] --> State1: power on
    State1 --> State2: authentication successful
    State2 --> State3: association successful
    State3 --> State2: disassociation
    State2 --> State1: deauthentication
    State3 --> [*]: power off
```

- State 1, unauthenticated and unassociated: the STA can receive and transmit management frames for discovery. It can send probe requests and receive beacons.
- State 2, authenticated but unassociated: the STA has completed 802.11 authentication (open system authentication is a formality in modern networks; shared key authentication uses WEP and is obsolete). It still cannot send data frames.
- State 3, authenticated and associated: the STA is associated with a BSS. In an open network it can now send data. In a secured network, the 4-Way Handshake (or SAE followed by the 4-Way Handshake) must complete before protected data frames can be exchanged.

Authentication here is link-layer authentication and should not be confused with the user authentication performed by 802.1X. Open system authentication does not prove identity at all; it simply exchanges two frames. The real authentication happens later through the PSK or the RADIUS exchange.

> [!important]+PMF changes the state machine's trust
>
> Without Protected Management Frames, any device can forge the deauthentication and disassociation frames that move a STA backwards through these states. PMF (IEEE 802.11w) protects those frames cryptographically. See [[Protected-Management-Frames]].

---

## 6. Discovery, roaming, and the distribution system

Discovery works in two ways. Passive scanning means listening for beacon frames that APs transmit periodically (typically every 100 time units, where one time unit is 1024 microseconds). Active scanning means sending probe requests on each channel and waiting for probe responses. Active scanning is faster but reveals the client's presence and can leak the SSIDs it is looking for in probe requests.

Roaming is the process of moving from one AP to another within the same ESS. The STA monitors signal strength; when the current AP's signal drops below a threshold, it probes for alternatives. It then sends a reassociation request to the new AP. The new AP contacts the old AP through the distribution system to obtain any buffered frames and, in enterprise networks, to obtain the client's cached keying material. Fast roaming mechanisms such as 802.11r reduce the delay caused by a full 802.1X re-authentication at every AP. Poor roaming design is a common cause of wireless voice and video problems.

The distribution system is usually a wired Ethernet network, but the standard also defines a wireless distribution system (WDS) where APs link to each other by radio. WDS introduces extra security considerations because frames traverse multiple wireless hops.

---

## 7. Layer-2 forwarding and the AP as a bridge

An AP forwards frames between the wireless BSS and the wired LAN based on MAC addresses, which makes it a transparent bridge. This has an important security consequence: a successful wireless client appears to the wired network as just another MAC address on the LAN. If the wireless network is bridged into the same VLAN as servers, a compromised wireless client is already inside the trusted layer-2 domain. Good design places wireless clients in their own VLAN and uses firewall rules to restrict what they can reach. See [[Wireless-Network-Segmentation]].

The uplink from an AP to the LAN is typically an Ethernet frame carrying the 802.11 payload. The AP strips the 802.11 MAC header and builds an Ethernet header for the wired side. Address translation between the 48-bit addresses is one-to-one because both use the same MAC address format, but the To DS and From DS bits in the 802.11 frame determine which address fields carry the source and destination. This is described in the frame structure table in [[Wireless-Management-Frames]].

---

## 8. Observing the architecture in a lab

These commands inspect your own AP and client. They do not transmit anything.

```bash
# Show your interface's current link state: SSID, AP BSSID, channel, signal, and data rates
iw dev wlan0 link

# Scan and list the BSSIDs and SSIDs your own radio can hear (passive, no association)
iw dev wlan0 scan | grep -E 'BSS |SSID:|freq:|RSN:|WPA:'

# Show the neighbour table of a Linux client, useful for checking the AP's MAC address
ip neigh show dev wlan0
```

The `iw dev wlan0 scan` output groups results by `BSS` line, followed by `freq` (the channel frequency), `SSID`, and security information such as `RSN:` or `WPA:`. The `ip neigh` command shows the AP as a neighbour entry with its MAC address. Compare this with the BSSID from `iw link` to confirm you are looking at your own AP. Do not use the list of other BSSIDs for anything.

To see the architecture from a wired perspective, log into your own Linux AP or router and inspect the bridge:

```bash
# Show which interfaces are bridged on your own AP (illustrative, Linux bridge tools)
bridge link show
```

This confirms whether the wireless interface is bridged to the wired LAN or routed through a separate interface, which determines the segmentation posture described above.

---

## 9. Security implications of architecture

Several structural features of the architecture affect security design.

- The AP is a single point of enforcement for its BSS. If it is misconfigured or compromised, every client in that BSS is exposed. This makes AP configuration and management access critical.
- An ESS spans multiple APs, so a weak AP in the same ESS undermines the whole network. All APs must be configured consistently.
- Open system authentication provides no identity check by itself. Real authentication must come from the PSK/SAE handshake or 802.1X.
- Management frames are broadcast and unprotected by default. PMF is the standard fix.
- The distribution system is a trusted path. If an attacker can reach it (for example through a rogue AP plugged into an unused Ethernet port), they can bypass wireless security entirely.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [RFC 5247: Extensible Authentication Protocol (EAP) Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — B. Aboba, D. Simon, P. Eronen, IETF, August 2008. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
