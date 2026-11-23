---
title: Wireless Eavesdropping
aliases:
  - Wi-Fi Sniffing
  - Wireless Packet Capture
  - Passive Wireless Interception
tags:
  - network-security
  - wireless-security
  - confidentiality
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Eavesdropping

> [!info]+ Key idea
>
> Wireless eavesdropping is the passive capture of 802.11 radio frames by an adapter in monitor mode. Because radio is a shared medium, anyone within range can record frames without joining the network; encryption and higher-layer protocols such as TLS determine how much of that recording is actually readable.

> [!warning]+ Authorized use only — own AP, own clients, prepared captures
>
> Capture traffic only from your own access point and your own client devices, in an isolated lab, or use a prepared packet capture. Never capture third-party traffic, never collect real credentials, and never place an adapter in monitor mode to listen to networks you do not own.

## 1. What wireless eavesdropping is

Wireless eavesdropping (also called sniffing) means recording the frames that devices transmit over the air. On a wired Ethernet switch, a host normally receives only frames addressed to it. On a wireless network, every transmission is a radio broadcast within its coverage area, so a receiver with the right hardware and settings can hear everything on that channel.

The technique is passive: the observer sends nothing, which makes detection by the victims essentially impossible through the network itself. This is why the primary defences are cryptographic rather than detective. The captured frames include:

- management frames (beacons, probe requests, association frames) which are unencrypted even on protected networks;
- data frames carrying upper-layer protocols such as DNS, DHCP, ARP, TCP, and HTTP, which are encrypted only if the WLAN uses WEP, WPA, WPA2, or WPA3 and the observer knows the key.

Understanding [[Wireless-Reconnaissance]] is a prerequisite, because the same monitor-mode setup and channel selection apply.

## 2. Prerequisites and related notes

Read [[IEEE-802.11-Architecture]], [[Wireless-Channels]], [[WEP]], [[WPA]], [[WPA2]], [[WPA3]], [[Wireless-Reconnaissance]], and [[Wireshark-for-Wireless]] first. Concepts from [[TLS]] explain why HTTPS traffic remains protected even if the WLAN encryption is broken.

## 3. Frame types and fields relevant to capture

A captured 802.11 frame consists of a radiotap header (added by the capture driver, not part of the frame on the air), the 802.11 MAC header, the frame body, and a Frame Check Sequence. The MAC header fields most useful to an eavesdropper are:

| Field | Size | Use in analysis |
|---|---|---|
| Frame Control type/subtype | 2 + 4 bits | Distinguishes management (0), control (1), data (2) |
| To DS / From DS bits | 1 bit each | Indicate direction and how many address fields are used |
| Address 1 (`wlan.da`) | 6 octets | Receiver |
| Address 2 (`wlan.sa`) | 6 octets | Transmitter |
| Address 3 (`wlan.bssid`) | 6 octets | Usually the BSSID |
| Sequence Control | 2 octets | Detects retransmissions and reordering |
| Protected Frame bit | 1 bit | Shows whether the body is encrypted |

Data frame subtypes include 0 (Data) and 8 (QoS Data), plus null-function variants 4 and 12 that carry no body. When a data frame is protected, the body contains an IV (initialization vector) and the encrypted payload plus a MIC. In [[WPA2]] with CCMP (AES in Counter Mode with CBC-MAC), the IV is a 48-bit packet number used as a nonce for encryption and replay protection. Reuse of that nonce is the heart of [[KRACK-Fundamentals]].

The encapsulation matters for analysis: 802.11 data frames carry an LLC/SNAP header (a small header that identifies the upper-layer protocol) before the IP packet. Wireshark decodes this automatically, so after decryption you can see IP, TCP, and DNS as usual.

## 4. Monitor mode and channel selection

A managed-mode adapter discards frames not addressed to it and refuses to record the air as a passive observer. Monitor mode exposes every frame received on the current channel to the operating system, wrapped in a radiotap header that records channel, signal strength, noise, and timestamp. Without monitor mode, passive eavesdropping on other devices is impossible; with it, the observer sees management frames from all APs on that channel and all data frames transmitted within range.

Channel selection is the second critical factor. A single radio tunes to one channel (or one wide channel block) at a time. To capture a BSS on channel 6 you must lock the adapter to channel 6:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 interface add wlan0mon type monitor
sudo ip link set wlan0mon up
sudo iw dev wlan0mon set channel 6
sudo tshark -i wlan0mon -w /tmp/lab-capture.pcapng
```

`iw list` first confirms the adapter supports monitor mode. Locking the channel captures everything on that channel but nothing elsewhere. Channel hopping (`airodump-ng --channel 1,6,11`) covers more ground but samples each channel only part of the time and will miss short conversations. For reliable capture of a known lab BSS, lock the channel. In 5 GHz and 6 GHz, wider channels and regulatory limits apply; respect your local rules and keep power within permitted levels.

## 5. Normal versus abnormal behaviour at the capture layer

For eavesdropping there is no "abnormal frame" in the target network: the traffic is normal, and the abnormality is the presence of an unauthorised receiver. Defenders can only infer it indirectly:

- a client that associates but sends no traffic (possible monitoring or rogue device);
- unexpected RF noise or a device operating in monitor mode cannot be detected remotely because it transmits nothing;
- physical discovery of an adapter with an external antenna in a sensitive area.

The inability to detect a purely passive listener is the key point of this note: prevention is the only practical control.

## 6. Attack mechanism and prerequisites

Prerequisites: a monitor-mode-capable adapter within radio range of your lab BSS, knowledge of its channel, and — if you want to read data frames — the encryption key. The mechanism has three stages:

1. Capture management frames without a key. SSIDs, BSSIDs, channels, and security modes are visible immediately. This supports [[Wireless-Reconnaissance]].
2. Capture the four-way handshake (EAPOL-Key frames) when a client joins or reconnects. [[Deauthentication-Attacks]] can force a reconnect in your own lab.
3. If the network uses WPA2-Personal or WPA3-Personal and you know the passphrase (or obtain it via [[Wireless-Password-Attacks]]), derive the keys and decrypt the data frames in Wireshark. On enterprise networks with [[WPA2-Enterprise]], each session uses unique keys and only the RADIUS server and client hold them, so passive decryption is not possible with a single captured password.

```mermaid
flowchart TD
    A["Adapter in monitor mode, locked to BSS channel"] --> B["Capture raw frames with radiotap headers"]
    B --> C["Read cleartext management frames: SSID, BSSID, RSN"]
    B --> D["Capture EAPOL four-way handshake"]
    D --> E{"Known passphrase and personal mode?"}
    E -- Yes --> F["Derive PTK, decrypt CCMP/TKIP in Wireshark"]
    E -- No --> G["Data frames remain ciphertext"]
    F --> H["Analyse IP, TCP, DNS, HTTP with normal tools"]
    G --> I["Still enumerate devices and traffic patterns"]
```

The diagram shows two outcomes. Management frames are always readable, which is why reconnaissance is a companion to eavesdropping. Data decryption depends on both a captured handshake and knowledge of the passphrase. Without those, an observer can still profile devices and traffic volumes but not content.

## 7. Security weakness and impact

The underlying weakness is the broadcast nature of radio combined with the fact that many deployments still use weak or shared credentials. Specific contributing problems:

- WEP ([[WEP]]) is broken and can be cracked quickly; treat any WEP network as fully transparent.
- WPA/WPA2-Personal with a weak passphrase is vulnerable to offline guessing once a handshake is captured.
- Shared passwords mean every user can decrypt every other user's traffic on the same BSS.
- Open or captive-portal networks send everything in cleartext at Layer 2.

Impact: disclosure of DNS queries, browsing habits, unencrypted logins, and internal protocol traffic; exposure of personal data on open networks. Even where TLS protects content, metadata such as device MAC addresses, timing, and traffic volume is exposed.

Limitations: HTTPS and other TLS-protected protocols still protect application content if certificate validation is intact (see [[TLS]]). WPA3-Personal's SAE handshake resists the offline dictionary attack that makes WPA2-Personal handshake capture useful. Enterprise modes use per-session keys.([[WPA3-Enterprise]])

## 8. Detection methods

A purely passive eavesdropper cannot be detected from the air. Defensive effort therefore focuses on finding unauthorised transmitters (see [[Rogue-Access-Points]]) and on assuming that the medium is observable. Where you control the physical space, RF monitoring can locate active transmitters; [[Kismet]] will inventory devices and can alert on new BSSIDs, but it does not alert on a silent sniffer.

For analysing what an attacker could see, Wireshark is the tool. Apply these filters to your own capture:

```text
wlan.fc.type == 0
wlan.fc.type == 2
wlan.ssid == "LabNet"
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
wlan.fc.protected == 1
wlan.fc.type == 0 && wlan.fc.subtype == 12
eapol
```

`wlan.fc.type == 0` shows management frames; `== 2` shows data frames. `wlan.ssid` and the address filters scope the capture to your BSS. `wlan.fc.protected == 1` isolates encrypted frames — if this returns nothing on a network that should be protected, investigate. The deauthentication filter (subtype 12) is relevant because forced reconnects generate the handshakes an eavesdropper needs. `eapol` shows the four-way handshake frames needed for decryption. To decrypt in Wireshark: open Preferences, Protocols, IEEE 802.11, add a decryption key of type WPA-PWD with value `Lab-Only-Password-123` and SSID `LabNet`, then reload the capture. Only do this with your own credentials.

## 9. Prevention and mitigation

- Use [[WPA3-Personal]] with a long, unique passphrase, or [[WPA3-Enterprise]] with [[IEEE-802.1X]] for organisations.
- Retire [[WEP]] and WPA-TKIP entirely.
- Enable [[Protected-Management-Frames]] to protect management traffic from forgery.
- Use [[Wireless-Client-Isolation]] and [[Guest-Network-Isolation]] so a compromised or curious client cannot reach others.
- Require TLS everywhere so that even decrypted WLAN traffic does not reveal application content; use a VPN on hostile networks.
- Reduce RF leakage with power control and placement, understanding that this reduces opportunity, not capability.
- Never use a shared password in an environment where users should not read each other's traffic; use enterprise authentication.

## 10. Defensive detection and mitigation exercise

Objective: capture your own WLAN traffic, observe what is visible with and without the key, then strengthen the configuration.

1. Configure your lab AP with SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`. Associate your own client and generate harmless traffic such as DNS lookups to a lab server and an HTTP request to a lab web page.
2. Capture on a monitor-mode adapter locked to channel 6 for two minutes: `sudo tshark -i wlan0mon -w /tmp/lab-eavesdrop.pcapng`.
3. Open the capture in Wireshark. Apply `wlan.fc.type == 0` and record the SSID, BSSID, channel, and RSN IE — information visible without any key.
4. Apply `wlan.fc.protected == 1` and confirm data frames are encrypted. Without a key, attempt to follow a TCP stream and record that content is unreadable.
5. Add the WPA-PWD key with SSID `LabNet` in Wireshark's 802.11 preferences, reload, and reapply the filters. Confirm that DNS and the lab HTTP request become visible. This demonstrates what a passphrase-knowing observer can see.
6. Mitigate: reconfigure the AP to WPA3-Personal with a long passphrase and repeat. Confirm that captured handshakes no longer permit offline guessing in the same way and that HTTPS traffic remains unreadable. Optionally enable client isolation and verify that client-to-client frames are blocked.
7. Record the differences as a short report: what was visible in each configuration.

Verification: you should be able to state which fields were cleartext, which needed a key, and which were protected by TLS. Cleanup: remove the Wireshark decryption key, stop the capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, and restore `wlan0`.

## 11. Limitations and current practice

Capturing on one channel misses other channels; wide channels and channel bonding complicate analysis. A laptop adapter may not support injection, but passive capture usually works. Regulatory rules govern monitor mode and transmit power. Current industry practice accepts that the radio medium is observable and focuses on WPA3-Enterprise, TLS everywhere, and network segmentation rather than trying to prevent listening. For capture-based learning, [[Wireshark-for-Wireless]] and prepared PCAPs are the recommended route.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Wireshark User Guide — IEEE 802.11 and decryption](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Network Sniffing, Technique T1040](https://attack.mitre.org/techniques/T1040/) — MITRE, current. Accessed 2026-11-23.
