---
title: Data Frames
aliases:
  - 802.11 Data Frames
  - WiFi Data Frames
tags:
  - wireless
  - frames
  - data
  - encryption
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Data Frames

> [!info]+ Key idea
>
> Data frames carry the actual network traffic, normally an IP packet, and their header reveals the path through the access point while their body may be encrypted. The Protected Frame bit tells you at a glance whether encryption is applied.

## 1. Fundamentals: what data frames carry

Data frames are the frames that carry user traffic. When you open a web page over WiFi, the IP packets of that conversation are wrapped inside 802.11 data frames. The frame body holds the higher-layer payload, and the header tells the network where the frame came from and where it is going. The general structure and the Frame Control field are described in [[Wireless-Frames]].

There are two broad categories. A simple data frame has a subtype of 0000. A quality-of-service data frame, called QoS Data, has a subtype of 1000 and carries an extra QoS Control field. QoS is important because it gives different traffic different priority, so voice and video can be delivered more smoothly than bulk downloads. Most modern networks use QoS data frames even for ordinary traffic.

The body of a data frame may be encrypted. When encryption is used, the Protected Frame bit in Frame Control is set, and the body contains an encrypted payload plus a cryptographic integrity check. The header is never encrypted, because the access point and stations need it to route frames. This is why an observer can see device addresses and traffic patterns even on a secure network, but cannot read the contents.

Data frames are the frames that the Aircrack-ng tools need for key recovery. Airodump-ng captures them to collect a four-way handshake, and Aircrack-ng tests candidate passwords against the captured exchange. The relationship between the frames and the key is explained in [[Handshake-Concepts]].

> [!warning]+ Authorized lab only
>
> Capture data frames only from an access point you own or an isolated wireless lab. Do not collect traffic from third-party networks, and never attempt to recover real credentials.

## 2. Addressing and the distribution system

The four address fields of a data frame are interpreted using the To DS and From DS bits in Frame Control. The distribution system is the wired network behind the access point. A frame going from a station to the access point sets To DS, while a frame coming from the access point to a station sets From DS. The table below repeats the common cases because they are essential for reading a capture.

| To DS | From DS | Address 1 receiver | Address 2 transmitter | Address 3 |
|---|---|---|---|---|
| 0 | 0 | Destination station | Source station | BSSID |
| 0 | 1 | Destination station | BSSID | Source station |
| 1 | 0 | BSSID | Source station | Destination station |
| 1 | 1 | Destination station | Source station | BSSID |

In infrastructure mode, the BSSID is the MAC address of the access point. It appears in either Address 1 or Address 2 depending on direction. Address 3 usually carries the far end of the IP conversation, which is how a capture tells you which frames belong to which connection. The BSSID concept is explained in [[BSSID]].

A subtle point: the MAC addresses in the 802.11 header are link-layer addresses that change at each hop. When a frame enters the wired network, the access point builds a new Ethernet frame with a different header. The IP addresses inside remain the same. This is why a wireless capture and a wired capture of the same conversation have different MAC headers but identical IP packets.

## 3. Technical internals: encryption and the frame body

When a network uses WPA2 with CCMP, the Frame Body of a data frame contains several pieces. The CCMP header carries a packet number, which is a counter used to prevent replay. The encrypted payload contains the higher-layer data. The Message Integrity Check, often abbreviated MIC, protects the header and payload against modification. The Protected Frame bit signals that this processing has been applied.

CCMP is based on the Advanced Encryption Standard (AES) in Counter mode with CBC-MAC. It provides both confidentiality and integrity. The older TKIP, used by WPA, uses RC4 with a different integrity construction and is deprecated. The protocols are compared in [[Wireless-Encryption-Linux]] and the generations in [[WPA-Linux]] through [[WPA3-Linux]].

The packet number matters for replay protection. A receiver keeps track of the highest packet number seen for each key and discards frames with a lower number. An attacker cannot simply record and replay an old frame. This is one reason captured data cannot be replayed to inject traffic, and it is a key difference between passive capture and active injection.

The four-way handshake does not encrypt data itself. It derives the keys that subsequently encrypt data frames. Understanding this separation is essential: a capture of the handshake plus encrypted data gives an auditor enough material to test passwords, but the handshake alone does not contain the password. The distinction is developed in [[Handshake-Concepts]] and [[Four-Way-Handshake]].

### 3.1 QoS Control

A QoS Data frame carries a two-byte QoS Control field between the sequence control and the frame body. It includes a Traffic Identifier (TID), which classifies the traffic, and fields for acknowledgements and power management. The TID maps to access categories such as voice, video, best effort, and background. An access point uses these categories to decide which frame to send first.

For an analyst, QoS fields reveal the type of traffic even when the payload is encrypted. A stream of frames with the voice TID is likely a voice call. This metadata can be sensitive, which is another reason link-layer encryption does not provide full privacy.

### 3.2 Aggregation

Modern standards allow several higher-layer packets to be combined into one frame. Two mechanisms exist. A-MSDU packs several MSDUs into one frame body before encryption. A-MPDU packs several complete subframes into one physical transmission. Both reduce overhead but change how an analyst should count frames. Wireshark labels these structures clearly, so use the dissector rather than hand-counting. See [[Wireless-Frames]] for the general topic and [[Capture-Quality]] for how aggregation affects capture planning.

## 4. Practical: inspecting data frames on Linux

The following commands examine data frames in a capture from your own lab network. They assume a saved capture file created as described in [[Packet-Capture-Wireless]].

```bash
# Count data frames by subtype and protection bit
tshark -r lab_capture-01.cap -Y 'wlan.fc.type == 2' \
  -T fields -e wlan.fc.type_subtype -e wlan.fc.protected | sort | uniq -c
```

Type 2 is data. Subtype 0 is a plain data frame, and subtype 8 is QoS Data. The field `wlan.fc.protected` is one when the Protected Frame bit is set. If your secured lab network shows any data frame with protected equal to zero, investigate, because that would indicate unencrypted traffic.

```bash
# Show the address fields of the first ten data frames
tshark -r lab_capture-01.cap -Y 'wlan.fc.type == 2' -c 10 \
  -T fields -e frame.time_relative -e wlan.fc.ds -e wlan.ra -e wlan.ta -e wlan.da -e wlan.sa
```

The field `wlan.fc.ds` shows the To DS and From DS bits. The receiver address, transmitter address, destination address, and source address are printed separately. Comparing them to the addressing table above confirms your understanding. The `frame.time_relative` column shows timing.

```bash
# Extract EAPOL frames from a WPA2 handshake capture
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e frame.time_relative -e eapol.type
```

EAPOL frames are data frames carrying the Extensible Authentication Protocol over LAN. A four-way handshake normally produces four of them in sequence. The time between them is small. Seeing four EAPOL frames confirms that the handshake was captured, which is the precondition for an offline password test described in [[Wordlist-Based-Auditing]].

> [!tip]+ Verify before testing
>
> Before running a password test, confirm that the capture contains all four EAPOL frames and that the beacon and association frames are present. A partial handshake cannot be used, and this is the most common reason an offline test fails. See [[Capture-Quality]].

## 5. Security analysis: what data frames expose

On a secured network, the payload of a data frame is encrypted, but the header is not. An observer learns the BSSID, the client addresses, the direction of traffic, the amount of traffic, and the QoS class. This metadata can reveal when a device is active and what kind of application is in use. It is a fundamental limitation of link-layer security and is why application-layer encryption remains necessary even on a secured WiFi network.

On an open network, the entire IP packet is visible. An observer can read unencrypted protocols directly. This is why public networks without encryption are unsafe for sensitive traffic unless the application itself provides encryption. On a lab network you can demonstrate this safely with a simple unencrypted HTTP request and a capture.

The Protected Frame bit is a useful audit signal. If a network claims WPA2 but a client sends unprotected data frames, either the network is misconfigured or the client is associating to a different network. Investigate by checking the BSSID of those frames. If the BSSID differs from your access point, you may be seeing a neighbour or a rogue device, which is a check described in [[Rogue-Access-Points-Linux]].

> [!important]+ Encryption does not prove identity
>
> A network can be encrypted and still be a rogue access point. Encryption protects the radio link; it does not prove who operates the other end. Authentication of the network, described in [[Wireless-Authentication-Linux]], is a separate control.

Attacks on data frames include replay, which is blocked by packet numbers, and injection, which requires the ability to transmit. The Aircrack-ng suite uses injection mainly to generate traffic or to trigger a handshake, not to read data directly. See [[Aireplay-ng]] for the mechanism and limitations.

## 6. Advanced: frame validation and capture integrity

A robust analysis pipeline validates frames before trusting them. Check that the frame length matches the captured length, that the header fits inside the frame, and that the Frame Check Sequence is valid. Wireshark reports these conditions as expert information. Frames that fail validation may be noise, partial captures, or deliberate malformed frames. Treating them as valid can produce misleading statistics.

Radiotap headers are added by the capture driver and contain metadata such as signal strength, channel, and data rate. They are not part of the 802.11 frame. Confusing radiotap metadata with frame fields is a common error. When computing statistics about a transmitter's signal strength, use radiotap fields; when identifying the transmitter, use the 802.11 address fields.

Automation with Python and a parsing library lets you process large captures. Always keep values in the form the library provides, validate before use, and avoid converting addresses to integers unless a comparison requires it. A small self-check that counts frames by type and compares the total with the capture file's frame count is a worthwhile guard against parsing mistakes.

For performance, filter at capture time rather than parsing everything later. Selecting one channel and one BSSID reduces disk use dramatically on busy networks. This is the subject of [[Wireless-Channel-Selection]] and [[BSSID-and-Client-Analysis]].

## 7. Evolution of the data frame

The data frame has changed comparatively little across standards, even though the radio layer beneath it has changed a great deal. The 1997 standard already defined a basic data frame with the familiar address fields and sequence control. The 802.11e amendment added the QoS Data subtype and the QoS Control field to support prioritisation. The 802.11n amendment added aggregation and Block Acknowledgement so that high data rates could be used efficiently. The 802.11i amendment did not change the frame layout but introduced the protected frame format with CCMP and the strict packet-number rules.

This layering is worth understanding because it explains why a capture tool can read addressing and QoS fields on networks from many generations. The header is stable; the encryption and the radio modulation are not. When you read a capture, you are mostly interpreting a format that has been consistent for two decades, with a few optional fields added over time. That stability is why the same Wireshark dissector serves both an old 802.11b network and a modern one.

The body has changed more. Early protected frames used WEP and then TKIP, both now deprecated. Modern networks use CCMP, and WPA3 introduces GCMP, which uses the Galois Counter Mode. Each generation adds a different header and integrity construction in the body while leaving the outer frame intact. When identifying the security suite from a capture, read the RSN information element in the beacon rather than guessing from the frame body, because the body is encrypted and its structure is not visible without the key. See [[Wireless-Encryption-Linux]] for the comparison.

## 8. Worked lab scenario

Imagine you capture your own lab network while a client downloads a file. You see repeated QoS Data frames with the To DS bit set, each acknowledged by the access point. The receiver address is your access point's BSSID, and the source address is your client. The destination address in Address 3 is the IP address of a local server. Periodically you see a Block Acknowledgement from the access point covering a group of frames. This is ordinary traffic and provides a baseline.

Now associate a second client and repeat the download. The access point interleaves frames from both clients, and the QoS fields show that one stream is marked as background while the other is best effort. The background stream waits longer during contention. This illustrates how the QoS Control field affects real behaviour. Finally, enable a guest network with no encryption on the same access point and repeat once. In the capture the Protected Frame bit is now zero, and a tshark query for DNS will show the names being resolved in the clear. That is a safe, owned-lab demonstration of why encryption matters, and it gives you concrete evidence to include in a defense report. Throughout, keep transmit power low and confirm that no third-party network is within range.

## 9. Common mistakes

A common mistake is assuming the destination address in the 802.11 header is the final IP destination. The link-layer destination changes at each hop, so in infrastructure traffic it is usually the access point, not the remote server.

Another mistake is treating a protected data frame as proof that the network is WPA2 or WPA3. Encryption alone does not identify the protocol. Check the RSN information element in beacons or the EAPOL exchange, as described in [[WPA2-Linux]].

A third mistake is confusing EAPOL frames with data payload. They are data frames whose body carries an authentication protocol, and their significance is the key exchange, not the user traffic.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
