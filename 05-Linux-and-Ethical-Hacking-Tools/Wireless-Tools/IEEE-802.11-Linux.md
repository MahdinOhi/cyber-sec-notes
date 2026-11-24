---
title: IEEE 802.11 on Linux
aliases:
  - 802.11 Linux
  - IEEE 802.11 Standards
tags:
  - wireless
  - ieee
  - standards
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# IEEE 802.11 on Linux

> [!info]+ Key idea
>
> IEEE 802.11 is the family of standards that defines wireless LANs, and Linux implements it through a layered driver stack. Knowing which part of the standard a tool touches explains why some operations work on one adapter and not another.

## 1. Fundamentals: what the standard defines

IEEE 802.11 is a set of rules published by the Institute of Electrical and Electronics Engineers for wireless local area networks. The number 802 refers to the IEEE committee for local and metropolitan area networks, and 11 is the specific working group for wireless LANs. When people say a device supports 802.11ac or 802.11ax, they are naming an amendment to this family.

The standard defines two main layers. The Physical layer, often shortened to PHY, describes how bits become radio signals: the frequency, modulation, and coding. The Media Access Control layer, shortened to MAC, describes how devices share the air and how frames are addressed. Together these correspond to the bottom two layers of the networking model and sit below IP. The frame types that the MAC layer defines are the subject of [[Wireless-Frames]].

Linux does not implement IEEE 802.11 as a single program. It spreads the work across the kernel and userspace. The kernel provides the generic machinery, and hardware vendors provide drivers that control specific chips. Userspace tools such as `iw` and the Aircrack-ng suite send commands to the kernel and receive frames from it. This split is the reason that support for a feature depends on the driver as well as the kernel. The inspection commands are shown in [[Wireless-Interface-Inspection]].

The standard matters in security because it fixes the format of every frame. An auditor who understands the frame format can tell a real beacon from a forged one, can see whether management frames are protected, and can identify the exact point at which a handshake is captured. All of that is grounded in the IEEE specification, not in guesswork.

## 2. History and the amendment family

The original 802.11 standard was published in 1997. It specified 1 and 2 megabit per second operation in the 2.4 GHz band. Amendments followed at roughly three-year intervals, each adding capability. The table below summarises the most relevant ones for security work.

| Amendment | Year published | Main contribution |
|---|---|---|
| 802.11-1997 | 1997 | Original 1 and 2 Mbit/s operation |
| 802.11b | 1999 | 5.5 and 11 Mbit/s using DSSS |
| 802.11a | 1999 | 5 GHz operation using OFDM up to 54 Mbit/s |
| 802.11g | 2003 | OFDM brought to the 2.4 GHz band |
| 802.11i | 2004 | Security framework that became WPA2 |
| 802.11n | 2009 | MIMO, channel bonding, higher throughput |
| 802.11ac | 2013 | Wider channels and downlink multi-user MIMO |
| 802.11ax | 2021 | Efficiency improvements, officially WiFi 6 |
| 802.11be | Draft at time of writing | WiFi 7, wider channels and multi-link operation |

The year column gives publication years of the completed standard documents where applicable. The 802.11i amendment is especially important because it defined the Robust Security Network (RSN) framework, including the four-way handshake and the Counter Mode with Cipher Block Chaining Message Authentication Code Protocol, abbreviated CCMP. That work became the basis of WPA2, described in [[WPA2-Linux]] and [[Four-Way-Handshake]].

> [!note]+ Draft standards
>
> A standard can be in draft status for years before publication. Features in a draft may change. This note treats 802.11be as a draft and avoids making firm claims about its final security behaviour. Check the IEEE project page before relying on a draft feature.

The WiFi Alliance is a separate industry body that tests products for interoperability and assigns the friendly generation names. A certification is a promise that products work together, not a security guarantee. Security claims come from the IEEE text and from independent evaluation.

## 3. Technical internals: the Linux 802.11 stack

The Linux implementation of 802.11 is a set of cooperating components. Understanding the path a frame takes helps you predict which tool can see which part of the traffic.

```mermaid
flowchart TD
    HW["Wireless hardware and firmware"] --> DRV["Device driver"]
    DRV --> MAC["mac80211 MAC layer"]
    MAC --> CFG["cfg80211 configuration layer"]
    CFG --> NL["Netlink interface to userspace"]
    NL --> TOOLS["iw and Aircrack-ng tools"]
    CFG --> NET["Normal Linux network stack"]
```

Hardware and firmware handle the lowest radio tasks. The device driver translates kernel requests into hardware commands. The `mac80211` subsystem is the shared IEEE 802.11 MAC implementation used by many drivers; it handles frame construction, acknowledgements, retransmission, and scanning. The `cfg80211` subsystem provides the configuration interface and the regulatory rules. Userspace tools reach these layers through Netlink, a Linux inter-process communication mechanism. In monitor mode, frames are copied to userspace before the normal network stack consumes them, which is why an auditor can see management frames there.

The distinction between `mac80211` and fullmac devices matters in practice. A softmac device relies on the kernel's `mac80211` for the MAC layer. A fullmac device runs the MAC layer in firmware. Some fullmac devices support monitor mode but not frame injection, because the firmware does not expose raw transmission. This is a common cause of confusion when a capture works but an injection test fails. Details are in [[Driver-Compatibility]].

The regulatory domain is another kernel concept you will meet. Stored in `cfg80211`, it defines which frequencies and transmit powers are legal in a region. Setting the wrong region can make channels unavailable. The `iw reg get` command shows the current setting, and changing it incorrectly may violate local law. Always obey the rules for your location.

### 3.1 Frame fields defined by the standard

The IEEE standard fixes the layout of a management frame. Every management frame begins with a MAC header whose fields have defined sizes and meanings. The table below shows the core fields of the 802.11 MAC header as described in IEEE 802.11-2020. Sizes are in bytes.

| Field | Size | Purpose |
|---|---|---|
| Frame Control | 2 | Protocol version, frame type, subtype, and control flags |
| Duration or ID | 2 | Reserved time or association identifier |
| Address 1 | 6 | Receiver address |
| Address 2 | 6 | Transmitter address |
| Address 3 | 6 | Filtering address, often the BSSID |
| Sequence Control | 2 | Fragment and sequence numbers |
| Address 4 | 6 | Present only in some data frames |
| QoS Control | 2 | Present in quality-of-service data frames |
| Frame Body | Variable | Information elements or higher-layer data |
| Frame Check Sequence | 4 | Cyclic redundancy check for integrity |

The Address fields use MAC addresses, which are 48-bit hardware identifiers. Because the meaning of Address 1 to 3 changes with the frame type and with the values of the "To DS" and "From DS" bits in Frame Control, you must read them together. The BSSID, which is the MAC address of the access point in infrastructure mode, is discussed in [[BSSID]]. The body of a management frame is made of information elements, each with an ID, a length, and a value. Beacon frames are essentially a list of information elements, which is why airodump-ng can display the network name, channel, and security suite from one frame.

### 3.2 Sequence control and duplication

Sequence Control contains a sequence number and a fragment number. A receiver uses the pair to detect duplicates and to reassemble fragments. Duplicate detection is useful in analysis: if two frames have identical sequence numbers and addresses, one may be a retransmission rather than an attack. Confusing retransmissions with injected frames is a common analysis error, discussed in [[Capture-Analysis]].

### 3.3 The association state machine

The MAC layer defines a small state machine that every station passes through before it can send data. Understanding it makes a capture much easier to read, because the frame sequence follows the states directly.

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated
    Unauthenticated --> Authenticated: Authentication response
    Authenticated --> Associated: Association response
    Associated --> Authenticated: Deauthentication
    Authenticated --> Unauthenticated: Disassociation
```

In the unauthenticated and unassociated state, a station may scan and listen but cannot send data frames. It sends an authentication request, and the access point replies with an authentication response. This moves it to the authenticated but unassociated state. It then sends an association request, receives an association response, and reaches the associated state. In an open network, that is enough. In a protected network, the four-way handshake runs after association to derive the keys, as described in [[Four-Way-Handshake]]. Only after the handshake completes can encrypted data frames be exchanged.

Deauthentication and disassociation frames move a station backward through the states. In a correct implementation, only the station and its current access point should send these frames. The original standard did not authenticate them, which is the root of the deauthentication problem discussed in [[Deauthentication-Linux]]. The optional management frame protection amendment adds integrity checks to a subset of these frames; see [[Wireless-Defense-Linux]]. When reading a capture, place each frame on this state diagram. A deauthentication frame that arrives while a station is still associated, especially from an unexpected source address, is worth investigating.

## 4. Security analysis: where the standard helps and where it does not

The IEEE standard defines the mechanisms, but a secure network depends on using them correctly. Early security used Wired Equivalent Privacy (WEP), which the standard later deprecated because of design weaknesses. The replacement, the RSN framework, introduced stronger key management and integrity checks. The progression is covered in [[WEP-Linux]], [[WPA-Linux]], [[WPA2-Linux]], and [[WPA3-Linux]].

A key limitation of the original MAC design is that management frames are not encrypted or authenticated by default. Beacons, association requests, and deauthentication frames are sent in the clear unless an optional protection called 802.11w is used. This is what makes deauthentication attacks possible, as explained in [[Deauthentication-Linux]]. The mitigation is described in [[Wireless-Defense-Linux]].

> [!warning]+ Authorized lab only
>
> All analysis of frame formats and protocol behaviour must be done against an access point you own or a prepared capture. Do not inject frames toward networks you do not control, and do not attempt to recover real credentials.

Another security consideration is implementation quality. The standard can specify a correct protocol while a driver or firmware implements it badly. Bugs in handling information elements have led to device crashes and, in some cases, to code execution. Keeping firmware updated is therefore part of wireless defense. This is also why the Aircrack-ng project documents driver compatibility so carefully, as in [[Driver-Compatibility]].

Detection of protocol abuse relies on comparing observed frames with what the standard permits. A beacon that advertises impossible capabilities, a deauthentication frame from a source that is not the current access point, or an information element that changes unexpectedly are all suspicious. Building such detections is the subject of [[Wireless-Monitoring]].

## 5. Practical: seeing the standard in Linux

The following commands expose the features described above on a Linux system with a compatible adapter. They are safe to run on your own hardware.

```bash
# Show the driver and capabilities of a wireless device
iw list

# Show regulatory domain and enabled channels
iw reg get

# Inspect the current association and security suite
iw dev wlan0 link

# Show station statistics for the current connection
iw dev wlan0 station dump
```

The `iw list` command prints supported bands, frequencies, and interface modes. The `iw dev wlan0 link` command shows the connected access point, signal strength, and the security suite in use, such as WPA2 with CCMP. The `iw dev wlan0 station dump` command works on an access point interface and lists connected stations with their capabilities. These commands read kernel state; they do not change anything.

To see raw frames and confirm the field layout yourself, use a monitor-mode interface and a capture tool:

```bash
# Put the adapter into monitor mode using airmon-ng
sudo airmon-ng start wlan0

# Capture a small number of beacons to a file
sudo tcpdump -i wlan0mon -c 20 type mgt subtype beacon -w lab_beacons.pcap
```

The `tcpdump` filter `type mgt subtype beacon` selects management frames of the beacon subtype. The `-c 20` option stops after twenty frames, and `-w` writes the capture to a file. Open that file in Wireshark to inspect the fields listed in the table above. The capture workflow is described in [[Packet-Capture-Wireless]], and the analysis of what the fields mean is in [[Capture-Analysis]].

> [!tip]+ Verify, do not assume
>
> If a command reports "Operation not supported," the driver or hardware lacks that feature. Confirm with `iw list` rather than assuming the tool is broken. A large share of wireless troubleshooting is matching a requested operation to actual hardware support.

## 6. Advanced: standards conformance and research

Professionals sometimes need to check whether a device follows the standard. This is done by capturing traffic and comparing frame fields and state transitions to the specification. For example, a device that sends a deauthentication frame with a reason code the standard reserves is behaving incorrectly. Another example is a station that accepts a beacon advertising an unsupported cipher. These checks require the IEEE document itself, because summaries omit edge cases.

Automation is possible with scripting libraries that build and parse 802.11 frames. The Scapy library can construct frames field by field, which is useful for teaching and for controlled lab tests. Educational reimplementations must be labelled as such; this series uses Scapy only in a lab context and always notes that the resulting frames are synthetic. Because Scapy writes raw frames, it is subject to the same driver limitations as Aircrack-ng.

At enterprise scale, conformance matters for compatibility and for security. A fleet of access points from different vendors must agree on information elements for roaming to work. A mismatch can cause stations to cling to a weak access point instead of roaming, which creates both performance and security problems. Wireless defense at that scale combines configuration standards with continuous monitoring, as in [[Wireless-Defense-Linux]].

## 7. Common mistakes

One mistake is treating the WiFi Alliance generation name as a security level. WiFi 6 describes efficiency and speed features, not a guarantee of WPA3. Security depends on the RSN configuration, not the generation label.

A second mistake is assuming newer hardware supports every mode. Monitor mode, injection, and access point mode are separate capabilities listed by `iw list`. A device can support one without the others.

A third mistake is relying on second-hand summaries of frame formats when precision matters. Use the IEEE specification or a reputable protocol reference, and state which revision you consulted. This note uses IEEE 802.11-2020.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE 802.11 working group project page — IEEE Standards Association, current. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED 6" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-6. Accessed 2026-11-25.
