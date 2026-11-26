---
title: Wireless Penetration Testing
aliases:
  - Wireless Pen Test
  - Wi-Fi Penetration Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Wireless Penetration Testing

> [!info]+ Key idea
>
> Wireless penetration testing assesses Wi-Fi networks and radio protocols for weak encryption, misconfigured access points, and rogue devices. Because radio signals cross physical boundaries, authorization must name the exact network and location being tested.

> [!warning]+ Authorization boundary
>
> Never attack a Wi-Fi network you do not own. Signals from a neighbor's network are not permission. Build a lab with your own access point and test only its service set identifier (SSID, the network name).

---

## 1. Definition and scope

Wireless penetration testing evaluates networks that use radio waves instead of cables. The most common target is Wi-Fi, based on the Institute of Electrical and Electronics Engineers (IEEE) 802.11 family of standards.

A typical engagement covers:

- Discovery of access points and client devices.
- Assessment of encryption and authentication settings.
- Review of network segmentation between wireless and wired networks.
- Detection of rogue access points.
- Client-side behavior, such as probe requests.
- Signal coverage and leakage outside intended areas.

The main standards are the IEEE 802.11 specifications and guidance from the Wi-Fi Alliance. Testing tools are documented in `05-Linux-and-Ethical-Hacking-Tools/`.

> [!note+] Terminology note
>
> An access point (AP) is a device that lets wireless clients connect to a network. A service set identifier (SSID) is the network name broadcast by the AP. A rogue access point is an unauthorized AP pretending to belong to the organization.

---

## 2. Why wireless testing exists

Wireless signals do not stop at walls. An attacker can often receive them from outside a building. A wired network requires physical access to a port; a wireless network may be reachable from a parking lot.

Wireless testing exists to verify encryption and isolation. A network using outdated protections such as Wired Equivalent Privacy (WEP) is weak. A network using Wi-Fi Protected Access 2 (WPA2) or WPA3 with strong passwords is much safer.

A second reason is rogue devices. An attacker can place an AP that mimics the corporate network. Clients may connect automatically. Testing checks whether the organization can detect such a device.

A third reason is segmentation. A guest Wi-Fi network should not reach internal servers. Testing from the guest network verifies the boundary.

---

## 3. The wireless testing process

```mermaid
flowchart TD
  A["Authorized SSID and location"] --> B["Discover access points"]
  B --> C["Identify encryption and authentication"]
  C --> D["Map client associations"]
  D --> E["Assess segmentation from the wireless segment"]
  E --> F["Check for rogue access points"]
  F --> G["Verify findings in the lab"]
  G --> H["Report with signal and location context"]
```

The diagram starts with an authorized SSID because radio tests can easily affect nearby networks.

Inputs and outputs:

- Input: the exact SSID, location, and written rules.
- Discovery output: AP names, channels, and security settings.
- Test output: verified weaknesses in encryption or segmentation.
- Final output: findings with evidence and location context.

Dependencies: a compatible wireless adapter, a lab AP, and permission to transmit. Decision points include which channels to observe and whether any test may transmit frames.

---

## 4. Depth level 1: fundamentals

A beginner should understand encryption modes.

- WEP is an old, broken protocol. It should never be used.
- WPA2 uses the Advanced Encryption Standard (AES) and is widely deployed. With a strong password it is secure for most purposes.
- WPA3 improves authentication and protects against offline guessing.

A safe lab exercise observes nearby APs without transmitting:

```bash
# Purpose: list visible access points in monitor mode on a lab adapter.
# Authorization: observation only, in your own lab area.
# Requires a monitor-capable wireless adapter.
iwlist wlan0 scan
```

Expected output: a list of APs with SSIDs, channels, and encryption flags. Interpretation: identify your lab AP and note its settings. Common errors: adapter does not support monitor mode. Limitation: hidden SSIDs may not appear. Defensive relevance: site surveys help find rogue APs.

> [!important]+ Observe before transmitting
>
> Passive observation is safe. Any active technique must target only your own lab AP. Do not send frames toward a network you do not own.

---

## 5. Depth level 2: core theory

Wireless testing rests on several ideas.

Broadcast medium. Radio is shared. Every device within range can hear transmissions. Encryption protects confidentiality, but management frames may still reveal information.

Association. A client selects an AP and authenticates. The four-way handshake in WPA2 establishes keys. A tester observes this handshake to understand the security level.

Isolation. A guest network should be separated from internal networks. This is usually enforced by a firewall or controller. Testing from the guest wireless segment proves whether isolation works.

Rogue detection. An unauthorized AP is a risk. Organizations use wireless intrusion detection systems (WIDS, a tool that monitors radio traffic for suspicious devices) to find them.

Coverage. Signal strength determines where the network can be reached. A signal that extends far outside the building increases exposure. A site survey measures this.

---

## 6. Depth level 3: technical internals

Several internals matter.

802.11 frames. Management frames carry association and authentication messages. Control frames manage the medium. Data frames carry user traffic. A tester reads these with a capture tool in monitor mode.

Channels and bands. Wi-Fi operates in the 2.4 gigahertz and 5 gigahertz bands, with newer standards also using 6 gigahertz. Channels define specific frequencies. Overlapping channels cause interference.

Handshake capture. In WPA2, the four-way handshake is exchanged when a client joins. Capturing it allows offline analysis of password strength in a lab. This must be done only on your own network with test credentials.

Deauthentication. A management frame can disconnect a client. Sending such frames is disruptive and is prohibited unless explicitly authorized in a lab. This note describes the mechanism only; do not use it on shared networks.

Client probing. Devices send probe requests for remembered network names. This can reveal networks a device has joined. A tester observes this only with authorization and avoids collecting personal data.

---

## 7. Depth level 4: practical implementation in a lab

Use an access point you own and a client device with a test profile.

Step 1, observe the lab AP:

```bash
# Purpose: confirm the lab AP settings and channel.
iwlist wlan0 scan | grep -A 5 "LAB_SSID"
```

Expected output: SSID, channel, signal level, and encryption. Interpretation: verify that encryption is WPA2 or WPA3. Common errors: the SSID is hidden. Limitation: output shape varies by tool. Defensive relevance: weak encryption is a clear finding.

Step 2, connect a test client and verify segmentation. From the guest wireless network, attempt to reach an internal lab host:

```bash
# Purpose: verify that guest wireless cannot reach internal lab hosts.
# LAB ONLY: both networks belong to the tester.
ping -c 2 192.168.100.10
```

Expected output: either replies or no response. Interpretation: replies mean segmentation failed. Defensive relevance: guest networks must be isolated.

Step 3, document the finding with the SSID, channel, location, and evidence. State that the test was limited to the lab AP.

> [!important]+ Illustrative output
>
> These outputs are illustrative. Run the commands in your lab and record real results. Do not test neighboring networks.

---

## 8. Depth level 5: advanced practice

At an advanced level, wireless testing covers enterprise authentication. WPA2-Enterprise uses the Extensible Authentication Protocol (EAP) with a RADIUS server (a server that authenticates network users). A tester reviews certificate validation on clients and server configuration.

Rogue AP hunting uses a WIDS or a directed scan. The tester maps AP locations by signal strength and reports any device not in the approved inventory.

Client-side testing checks whether devices connect to open networks automatically or accept evil twin APs (a rogue AP with the same name as a trusted one). This work must stay in a lab with test devices.

Reporting includes location context because signal propagation varies. A finding should state where the signal was observed. Remediation may include changing AP placement, reducing transmit power, or enabling stronger authentication.

Legal care is essential. In many jurisdictions, transmitting on certain frequencies or interfering with networks is regulated. A tester follows local rules and provider regulations.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing a neighboring network because it is visible.
- Using disruptive frames without authorization.
- Ignoring segmentation between wireless and wired networks.
- Reporting a weak signal as a security flaw.
- Collecting personal data from client probes.

Decision points:

- Is the test passive or active?
- Which SSID is in scope?
- Is any disruptive technique authorized?
- Which band and channels are relevant?

Completion criteria for this note:

1. Compare WEP, WPA2, and WPA3.
2. Explain why radio crosses physical boundaries.
3. Describe a safe segmentation test.
4. State when active testing is allowed.

---

## 10. Connection to Module 01

This note is the wireless target view from [[Types-of-Penetration-Testing]]. It relates to [[Network-Penetration-Testing]], [[Internal-vs-External-Penetration-Testing]], and [[Physical-Security-Assessment]]. Radio internals belong to `01-Networking-Fundamentals/` and `03-Network-Security/`.

---

## References

- [IEEE 802.11 Standards](https://standards.ieee.org/ieee/802.11/7042/) — IEEE. Accessed 2026-11-26.
- [Wi-Fi Alliance Security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance. Accessed 2026-11-26.
- [NIST Special Publication 800-153, Guidelines for Securing Wireless Local Area Networks](https://csrc.nist.gov/pubs/sp/800/153/final) — NIST. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Wireshark Documentation](https://www.wireshark.org/docs/) — Wireshark Foundation. Accessed 2026-11-26.
