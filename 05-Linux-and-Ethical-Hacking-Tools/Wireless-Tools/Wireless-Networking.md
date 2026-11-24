---
title: Wireless Networking
aliases:
  - Wireless Networking Fundamentals
  - WiFi Networking Basics
tags:
  - wireless
  - 802.11
  - fundamentals
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Networking

> [!info]+ Key idea
>
> Wireless networking sends data through radio waves instead of cables using the IEEE 802.11 family of standards. Understanding how radio, frames, and access points fit together is the foundation for both defending a wireless network and auditing one you own.

## 1. Fundamentals: what wireless networking is

Wireless networking is a way of connecting devices to a network using radio signals instead of physical cables. The common name for the technology family is WiFi, which is a trademark of the WiFi Alliance, an industry group that certifies products work together. The underlying technical standard is IEEE 802.11, a set of rules published by the Institute of Electrical and Electronics Engineers (IEEE). When this note says 802.11, it means the same family of rules that WiFi products follow.

The first 802.11 standard was published in 1997 and supported speeds of 1 and 2 megabits per second. It was slow by modern standards, but it established the basic ideas that still apply today: devices communicate over short-range radio, share a frequency band, and follow rules for taking turns speaking. Later amendments added higher speeds and better security. The history and security generations are covered in [[IEEE-802.11-Linux]] and [[WEP-Linux]] through [[WPA3-Linux]].

The standard is a family rather than a single document. The base specification is revised periodically, and lettered amendments add features. This is why you will see names such as 802.11b, 802.11g, 802.11n, 802.11ac, and 802.11ax. The WiFi Alliance gives consumer-friendly generation names to some of them: WiFi 4 for 802.11n, WiFi 5 for 802.11ac, WiFi 6 for 802.11ax, and WiFi 6E for 802.11ax extended into the 6 GHz band. Knowing both naming systems helps when reading a datasheet and a security advisory that refer to the same product.

| Amendment | Consumer name | Band | Key change |
|---|---|---|---|
| 802.11b | WiFi 1 | 2.4 GHz | Higher speed than the original using DSSS |
| 802.11a | WiFi 2 | 5 GHz | OFDM modulation and 5 GHz operation |
| 802.11g | WiFi 3 | 2.4 GHz | OFDM brought to 2.4 GHz |
| 802.11n | WiFi 4 | 2.4 and 5 GHz | MIMO and channel bonding |
| 802.11ac | WiFi 5 | 5 GHz | Wider channels and more spatial streams |
| 802.11ax | WiFi 6 and 6E | 2.4, 5, and 6 GHz | Better efficiency in dense environments |

DSSS means direct-sequence spread spectrum, and OFDM means orthogonal frequency-division multiplexing. MIMO means multiple-input multiple-output, the use of several antennas at once. You do not need to master these terms now; they are introduced where they matter in [[Frequency-Bands-Linux]] and [[IEEE-802.11-Linux]]. The practical point is that newer generations change how data is sent, but the frame structure and the need for security remain.

Wireless networking also maps onto the Open Systems Interconnection (OSI) model, a reference model that divides networking into seven layers. The 802.11 standard defines the Physical layer, which handles the radio signal, and the Media Access Control (MAC) sublayer of the Data Link layer, which handles frames and addressing. Above that, 802.11 networks carry ordinary IP packets just as Ethernet does. This layering explains why wireless attacks sit low in the stack and why tools such as Aircrack-ng work on frames rather than on TCP connections. It also explains why an encrypted wireless link and an encrypted web connection are separate controls: one protects the airwaves, the other protects the application data end to end.

A wireless network differs from a wired network in one important way: the medium is shared and open. In a wired Ethernet network, a device must be physically connected to a switch to communicate. In a wireless network, any device within radio range can hear the signals, and any device can try to join. This openness is why security matters so much. It is also why auditing a wireless network is possible from a nearby device without plugging in a cable.

Wireless networking matters in cybersecurity for three reasons. First, it is everywhere: homes, offices, airports, and cafes all use it. Second, the airwaves cannot be physically secured, so confidentiality and access control depend entirely on protocols. Third, attacks such as deauthentication and rogue access points work at the radio level, below the operating system's normal network controls. The defensive side of this topic lives in `03-Network-Security/Wireless-Security/`.

## 2. The pieces of a wireless network

A complete wireless network has several parts. Understanding each part helps you see where security controls apply.

A station (STA) is any device with a wireless network interface. A laptop, phone, printer, or camera with WiFi is a station. In Linux documentation you will often see the word station instead of client.

An access point (AP) is a device that stations connect to. The access point bridges the wireless network to a wired network, such as a home router connected to the internet. The access point broadcasts its name and manages associations. It is the central point of most wireless networks. See [[Access-Points-Linux]] for how Linux interacts with access points.

A wireless interface is the hardware and driver that lets a computer send and receive 802.11 frames. Every station has at least one. In Linux the interface appears as a network device such as `wlan0`. A single interface can operate in different modes, which are explained in [[Monitor-Mode]] and [[Managed-Mode]].

A basic service set (BSS) is the group of stations associated with one access point. It is the basic building block of 802.11. A set of access points sharing one network name forms an extended service set (ESS). These identifiers are explained in [[BSSID]] and [[SSID]].

A channel is a specific slice of the frequency band that the access point and stations use. Choosing a channel is like choosing which radio station to tune to. Channels and bands are explained in [[Channels-Linux]] and [[Frequency-Bands-Linux]].

> [!note]+ Infrastructure versus ad hoc
>
> Most networks use infrastructure mode, where every station talks through an access point. Ad hoc mode lets stations talk directly to each other without an access point. Ad hoc is rare today and is not the focus of this series.

## 3. Technical internals: how wireless communication works

Radio communication turns digital data into electromagnetic waves. A wireless interface uses a radio transmitter to send a signal on a chosen frequency and a receiver to listen for signals on that frequency. The data is changed into a waveform through a process called modulation, where properties of the wave such as amplitude or phase are varied to represent bits. Newer standards use more complex modulation to pack more bits into each signal, which is why they achieve higher speeds.

Because many devices share the same airwaves, 802.11 uses a rule called carrier sense multiple access with collision avoidance (CSMA/CA). Before transmitting, a station listens to see whether the channel is busy. If it is busy, the station waits for a random period and listens again. This reduces collisions, where two transmissions overlap and corrupt each other. It is different from the collision detection used in wired Ethernet, because a wireless device cannot easily listen while it transmits.

Communication is organised into frames, the 802.11 equivalent of Ethernet packets. There are three main types: management frames, which set up and maintain the network; control frames, which help deliver data and manage the medium; and data frames, which carry the actual user traffic. These are covered in [[Wireless-Frames]], [[Management-Frames]], [[Control-Frames]], and [[Data-Frames]].

Before a station can send data, it must go through discovery and association. The access point periodically broadcasts beacon frames that announce its presence, name, and capabilities. A station scans for these beacons, selects a network, and sends an association request. The access point replies with an association response. If security is enabled, an authentication and key-exchange step follows. Only after these steps can data frames flow. The four-way handshake that establishes WPA2 keys is explained in [[Four-Way-Handshake]].

The Linux kernel handles wireless networking through the `cfg80211` configuration subsystem and a driver for the specific hardware. Tools such as `iw` and `ip` talk to `cfg80211` to inspect and configure interfaces. The Aircrack-ng suite talks to the same layer through monitor mode. The interface inspection commands are shown in [[Wireless-Interface-Inspection]] and [[Airmon-ng]].

```bash
# Show wireless interfaces and their capabilities
iw dev

# Show the current regulatory domain and available channels
iw reg get
```

The `iw dev` command lists wireless devices, their mode, and their current channel. The `iw reg get` command shows the regulatory domain, which is the set of rules about which frequencies and power levels are legal in a region. Regulatory limits are enforced in the driver and firmware. Always follow the rules for your location.

## 4. Security analysis: why the airwaves are risky

Wireless networks face risks that wired networks do not. Because the signal travels through the air, an attacker does not need physical access to capture traffic. A receiver within range can record frames passively, and passive recording is very hard to detect. This is why encryption is essential: without it, anyone nearby can read the traffic. The encryption generations are compared in [[Wireless-Encryption-Linux]].

A second risk is that an attacker can transmit as well as listen. Because management frames are normally unauthenticated in older standards, an attacker can send forged frames to disrupt a network. Deauthentication attacks, covered in [[Deauthentication-Linux]], exploit exactly this. Newer protections such as 802.11w management frame protection are covered in [[Wireless-Defense-Linux]].

A third risk is impersonation. An attacker can set up a fake access point that looks like a legitimate one and trick stations into connecting. These are called rogue access points and evil twins, covered in [[Rogue-Access-Points-Linux]] and [[Evil-Twin-Linux]].

Attack prerequisites are modest: a wireless adapter that supports monitor mode and packet injection, and software such as the Aircrack-ng suite introduced in [[Aircrack-ng-Overview]]. The impact can range from loss of confidentiality to complete denial of service. Detection usually relies on monitoring for unusual frame patterns, which is the subject of [[Wireless-Monitoring]].

> [!warning]+ Authorized lab only
>
> Every wireless exercise in this series must use an access point you own or an isolated wireless lab. Never capture, inject, or interfere with third-party networks. Private address ranges such as 192.168.56.0/24 are suitable for the lab network behind your own access point.

## 5. Practical: observing a wireless environment on Linux

The following workflow uses a Linux machine with a compatible wireless adapter. It is intended for your own lab access point.

```bash
# Identify the wireless interface and its current mode
iw dev

# List supported bands, channels, and modes
iw list

# Check which interfaces and modes are available
airmon-ng
```

The `iw list` command is the authoritative source for what your hardware can do. It reports supported bands, frequency ranges, channel widths, and interface modes. Look for the modes section, where `monitor` indicates monitor mode support and `AP` indicates access point capability. If a mode is absent, the driver or hardware may not support it, which is a common cause of problems described in [[Driver-Compatibility]].

```bash
# Bring the interface down before changing mode
sudo ip link set wlan0 down

# Set the interface to monitor mode
sudo iw dev wlan0 set type monitor

# Bring the interface back up
sudo ip link set wlan0 up

# Confirm the new mode
iw dev wlan0 info
```

After these commands, `iw dev wlan0 info` should show `type monitor`. If it shows an error, check whether the interface name is correct and whether the driver supports monitor mode. Some drivers require stopping a conflicting network manager first, which is explained in [[Monitor-Mode-Problems]].

To confirm that frames are being received, use `airodump-ng`, described in [[Airodump-ng]]:

```bash
# Capture on the monitor interface, filtered to one lab channel
sudo airodump-ng wlan0mon -c 6
```

Expected output is a live table of access points and clients. The exact contents depend on your environment and are not reproduced here. Illustrative output must always be labelled as such; this series does not invent captured values.

## 6. Advanced: how Linux processes wireless frames

At the kernel level, a frame received by the wireless adapter is passed from the firmware and driver into the `mac80211` subsystem, which handles the Media Access Control (MAC) layer. From there it reaches `cfg80211` for configuration and then the normal Linux network stack if the frame is data for this host. In monitor mode, frames are delivered to userspace before normal processing, which is what allows tools to see management and control frames that would otherwise be discarded.

This path matters for auditing because it explains why a monitor-mode interface can capture frames that an ordinary interface never shows. It also explains why injection requires driver support: the tool writes a frame to the interface, and the driver must transmit it as-is. Not all drivers support this, which is why the Aircrack-ng project maintains a compatibility list referenced in [[Driver-Compatibility]].

For large captures, storage and processing become the limiting factors. A busy channel can generate thousands of frames per second, so a long capture can fill a disk quickly. Filter captures to the relevant channel and access point, as described in [[Wireless-Channel-Selection]] and [[Packet-Capture-Wireless]]. For automation, the `tshark` tool can read a capture and produce structured output for later analysis, a technique expanded in [[Capture-Analysis]].

## 7. Real-world scenarios

Imagine a small office with one access point and ten laptops. Each laptop scans the air, finds the access point by its name, associates, and completes security setup. Data frames then flow between the laptops and the access point, which forwards them onto the wired network. A nearby person with a laptop in monitor mode can hear the same frames. If the network has no encryption, that person can read unencrypted traffic. If it uses WPA2, the person can record the handshake but cannot read data without the key. This distinction between recording a handshake and recovering a password is central to the Aircrack-ng workflows and is explained fully in [[Handshake-Concepts]].

Now imagine the same office adds a second access point with the same name to improve coverage. The two access points form an extended service set and help roaming, where a laptop moves from one access point to another without losing its connection. Each access point still has its own BSSID, which is its unique radio address, as explained in [[BSSID]]. An attacker who broadcasts the same name from a stronger signal can attempt an evil twin attack, covered in [[Evil-Twin-Linux]]. The defender's response is to use authentication that proves the access point is legitimate and to monitor the air for unexpected transmitters, as in [[Wireless-Monitoring]] and [[Wireless-Defense-Linux]].

A third scenario is a home with older smart devices that support only WPA or WEP. These devices can force the whole network to use weaker security unless the network is segmented. Segmenting old devices onto a separate access point or guest network limits the damage and is a practical example of the defense principles in [[Wireless-Defense-Linux]].

## 8. Common mistakes

A frequent mistake is assuming that all wireless adapters support monitor mode and injection. Many consumer chipsets do not, and the Linux driver determines what is possible more than the hardware brand does. Check `iw list` before buying equipment for a lab.

Another mistake is confusing the frequency band with the channel. The band is a broad range such as 2.4 GHz, while a channel is a smaller 20 MHz or wider slice inside that band. These are separate ideas in [[Frequency-Bands-Linux]] and [[Channels-Linux]].

A third mistake is treating the wireless signal as if it stops at a wall. Radio signals pass through walls to varying degrees, so an "isolated" lab must be physically separated enough that the signal does not reach third-party networks. Reduce transmit power on your own access point for lab work.

## References

- IEEE Standard for Information Technology, "Telecommunications and Information Exchange Between Systems, Local and Metropolitan Area Networks, Specific Requirements, Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Getting Started" and "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "About Wi-Fi Alliance" — Wi-Fi Alliance, current. https://www.wi-fi.org/about-us/about-wi-fi-alliance. Accessed 2026-11-25.
- `ip(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ip.8.html. Accessed 2026-11-25.
