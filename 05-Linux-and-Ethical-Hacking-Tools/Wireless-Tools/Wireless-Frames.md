---
title: Wireless Frames
aliases:
  - 802.11 Frames
  - WiFi Frames
tags:
  - wireless
  - frames
  - mac
  - wireshark
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Frames

> [!info]+ Key idea
>
> An 802.11 frame is the basic unit of wireless communication, with a fixed header and a body whose meaning depends on the frame type. Learning to read the Frame Control field lets you tell management, control, and data frames apart in any capture.

## 1. Fundamentals: what a frame is

A frame is a structured block of bytes that devices exchange over a network. In wired Ethernet the block is called a frame or packet; in 802.11 the same idea applies, but the header is larger because wireless links need extra fields for addressing and medium control. The layout is fixed by the IEEE 802.11 standard, and the version this note uses is IEEE 802.11-2020.

Every frame has three logical parts. The header contains addressing and control information. The body carries the payload, which may be management information elements or higher-layer data such as an IP packet. The trailer contains a Frame Check Sequence, a four-byte checksum used to detect corruption on the radio link. The receiver recomputes the checksum and discards frames that do not match. This is a link-level integrity check, not a cryptographic one; an attacker can recompute it after changing a frame, so it does not prevent forgery.

There are three top-level frame types, identified by two bits in the Frame Control field.

Management frames set up and maintain the network. They carry information such as beacon announcements, probe requests, authentication, association, and deauthentication. They are the frames an auditor watches to understand the network and the frames an attacker abuses in deauthentication and rogue access point attacks. They are detailed in [[Management-Frames]].

Control frames help deliver data and manage the shared radio medium. They include Request to Send, Clear to Send, Acknowledgement, and Block Acknowledgement. They are short and carry no higher-layer data. They are detailed in [[Control-Frames]].

Data frames carry user traffic, normally an IP packet. They may be encrypted or unencrypted, and they include quality-of-service variants. They are detailed in [[Data-Frames]].

## 2. Why frame literacy matters for security

An auditor who can read frames gains several advantages. First, passive capture requires no interaction with the target, so it is difficult to detect. Second, the frame type and subtype tell you what is happening on the network even when the payload is encrypted, because management and control frames are usually sent in the clear. Third, many wireless attacks are simply crafted frames, so recognising the normal pattern makes the abnormal pattern obvious.

The Aircrack-ng suite works at this level. Airodump-ng reads management and data frames to list access points and clients, as described in [[Airodump-ng]]. Aireplay-ng transmits crafted control and management frames, as described in [[Aireplay-ng]]. Understanding the frame format turns these tools from magic commands into understandable actions.

> [!warning]+ Authorized lab only
>
> Capture and transmit frames only on an access point you own or an isolated wireless lab. Passive capture of third-party networks is illegal in many places and is outside the scope of this series. Do not collect real credentials.

## 3. Technical internals: the general frame structure

The diagram below shows the parts of a generic 802.11 MAC frame. The sizes are from IEEE 802.11-2020 and are measured in bytes.

| Field | Size | Purpose |
|---|---|---|
| Frame Control | 2 | Protocol version, type, subtype, and flags |
| Duration or ID | 2 | Medium reservation time or association identifier |
| Address 1 | 6 | Receiver address |
| Address 2 | 6 | Transmitter address |
| Address 3 | 6 | Filtering address |
| Sequence Control | 2 | Fragment number and sequence number |
| Address 4 | 6 | Used only in some data frames |
| QoS Control | 2 | Used only in QoS data frames |
| Frame Body | 0 to 7971 | Payload or information elements |
| Frame Check Sequence | 4 | Cyclic redundancy check |

The Frame Control field is the most important two bytes in the frame. Its layout is fixed.

| Frame Control bit | Name | Meaning |
|---|---|---|
| 0 to 1 | Protocol Version | Usually zero |
| 2 to 3 | Type | 00 management, 01 control, 10 data, 11 extension |
| 4 to 7 | Subtype | Identifies the specific frame within the type |
| 8 | To DS | Frame is going toward the distribution system |
| 9 | From DS | Frame is coming from the distribution system |
| 10 | More Fragments | Another fragment follows |
| 11 | Retry | Frame is a retransmission |
| 12 | Power Management | Station is in power-save mode |
| 13 | More Data | More frames are buffered for the station |
| 14 | Protected Frame | Frame body is encrypted |
| 15 | Order | Strict ordering is required |

The distribution system is the wired network that connects access points. The To DS and From DS bits tell you whether a frame is moving between the wireless and wired sides, and they change the meaning of the Address fields. A frame with both bits zero stays within one wireless cell. A frame with To DS set is going from a station to an access point toward the wired network. A frame with From DS set is coming from the access point toward a station.

```mermaid
flowchart TD
    FC["Frame Control two bytes"] --> TYPE["Type bits select management control or data"]
    TYPE --> SUB["Subtype bits select the exact frame"]
    SUB --> ADDR["Address fields interpreted using To DS and From DS"]
    ADDR --> BODY["Body holds information elements or payload"]
    BODY --> FCS["Frame Check Sequence detects corruption"]
```

The Protected Frame bit is especially useful in analysis. When it is set, the Frame Body is encrypted. For a data frame in a WPA2 network, this bit being set is expected. For a management frame, it being set indicates management frame protection is in use. Seeing it unset on a data frame in a network that claims encryption is a sign of a problem.

### 3.1 Address field interpretation

Because there can be up to four addresses, you must map them using the DS bits. The common cases are listed below.

| To DS | From DS | Address 1 | Address 2 | Address 3 | Address 4 |
|---|---|---|---|---|---|
| 0 | 0 | Destination | Source | BSSID | Not present |
| 0 | 1 | Destination | BSSID | Source | Not present |
| 1 | 0 | BSSID | Source | Destination | Not present |
| 1 | 1 | Destination | Source | BSSID | Not present |

Reading this table takes practice. In the common infrastructure case, a station sending to the access point sets To DS, so Address 1 is the access point's BSSID and Address 2 is the station. When the access point sends to the station, From DS is set, so Address 1 is the station and Address 2 is the BSSID. In both cases Address 3 carries the other end of the IP conversation. The BSSID is explained in [[BSSID]].

### 3.2 Common management frame subtypes

The subtype field distinguishes the frames you will see most often.

| Type | Subtype value | Common name |
|---|---|---|
| Management | 0000 | Association Request |
| Management | 0001 | Association Response |
| Management | 0100 | Probe Request |
| Management | 0101 | Probe Response |
| Management | 1000 | Beacon |
| Management | 1010 | Disassociation |
| Management | 1011 | Authentication |
| Management | 1100 | Deauthentication |
| Control | 1011 | Request to Send |
| Control | 1100 | Clear to Send |
| Control | 1101 | Acknowledgement |
| Data | 0000 | Data |
| Data | 1000 | QoS Data |

These values come from the standard and are what Wireshark displays as the subtype. They are the vocabulary of a capture.

### 3.3 Information elements in the frame body

The body of a management frame is a sequence of information elements. Each element begins with a one-byte element ID, a one-byte length, and then that many bytes of value. This simple structure lets a receiver skip elements it does not understand. A beacon frame is largely a list of these elements, and a tool such as airodump-ng reads only the ones it needs.

| Element ID | Name | What it reports |
|---|---|---|
| 0 | Service Set Identifier | The network name |
| 1 | Supported Rates | Data rates the device supports |
| 3 | DS Parameter Set | The channel the network uses |
| 5 | Traffic Indication Map | Power-save buffer information |
| 11 | SSID list in probe requests | Requested network name |
| 48 | RSN | WPA2 security suite and capabilities |
| 221 | Vendor Specific | TLVs including WPA information |

Vendor-specific elements use element ID 221 and carry a type-length-value structure inside. WPA, which predates the standardised RSN element, is advertised this way. This is why Wireshark shows WPA information under a vendor-specific tag while WPA2 appears under RSN. Recognising the difference helps when identifying which security generation a network supports, a topic expanded in [[WPA-Linux]] and [[WPA2-Linux]].

A practical detail: an access point can hide its network name by sending an empty SSID element in beacons. This does not make the network secure. Stations still reveal the name in probe requests, and a passive listener sees it when a client connects. Hidden SSIDs are a misconception addressed in [[SSID]] and are not a defense.

## 4. Practical: reading frames on Linux

The best way to learn frame structure is to capture a few frames from your own lab access point and inspect them. The following workflow uses a monitor-mode interface and Wireshark or tshark.

```bash
# Start monitor mode on the lab adapter
sudo airmon-ng start wlan0

# Capture a short sample of all frames on one channel
sudo timeout 20 airodump-ng wlan0mon -c 6 -w lab_capture --write-interval 1
```

The `-c 6` option locks capture to channel 6, which must match your lab access point. The `-w` prefix names the output files, and `--write-interval 1` writes data every second so the capture is usable even if stopped early. The `timeout` command limits the run to twenty seconds. Stop the capture with Ctrl-C if needed. The resulting `.cap` file can be opened in Wireshark.

Use tshark to summarise frame types without opening the graphical tool:

```bash
# Count frames by type and subtype in a saved capture
tshark -r lab_capture-01.cap -T fields -e wlan.fc.type -e wlan.fc.subtype | sort | uniq -c
```

Here `-r` reads the file, `-T fields` outputs selected fields, and `-e` names each field. The `wlan.fc.type` and `wlan.fc.subtype` fields come from Wireshark's 802.11 dissector. Piping to `sort` and `uniq -c` counts occurrences. This is a quick way to see whether a capture contains the frames you expected.

```bash
# Show only beacon frames with their source address
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' -T fields -e wlan.sa -e wlan.ssid
```

The display filter `wlan.fc.type_subtype == 8` selects beacons. The fields `wlan.sa` and `wlan.ssid` show the source address and network name. Filters are covered in more detail in [[Capture-Analysis]] and in `03-Network-Security/Wireless-Security/`.

> [!tip]+ Validate your understanding
>
> Pick one beacon in a capture and identify, by hand, the value of each Frame Control bit, then check whether Wireshark agrees. This exercise turns the field tables from theory into skill.

## 5. Security analysis: what frames reveal and what they hide

Management and control frames are normally unencrypted. This means an observer can see network names, addresses, channels, and authentication attempts even on a secured network. It also means an attacker can forge them. The standard's optional management frame protection, 802.11w, authenticates a limited set of management frames but is not universal. See [[Wireless-Defense-Linux]].

Data frames in a protected network have encrypted bodies, so their IP payload is hidden. However, the header remains visible, so an observer can still learn which devices are active and how much traffic they send. This metadata leakage is inherent to the protocol and is one reason link-layer encryption does not replace application-layer encryption such as HTTPS.

The Frame Control flags help detect manipulation. A frame with the Retry bit set is a retransmission, which is normal on a busy channel. A sudden flood of deauthentication frames with unusual reason codes is not normal and points to an attack, as explained in [[Deauthentication-Linux]]. A beacon with a valid Frame Check Sequence but an impossible capability field may be crafted. Detection relies on knowing the legitimate baseline, which is built by [[Wireless-Monitoring]].

> [!important]+ Integrity check is not authentication
>
> The Frame Check Sequence detects accidental corruption, not malicious change. Anyone who rewrites a frame can recompute the checksum. Only cryptographic integrity checks, such as those in CCMP and GCMP, provide protection against deliberate modification.

## 6. Advanced: frame aggregation and efficiency

Newer standards introduced aggregation, where several higher-layer packets are packed into one physical transmission. In 802.11n and later, the data frame body can carry an aggregate of multiple MAC service data units. This reduces the overhead of headers and acknowledgements. For an analyst, aggregation means one frame on the wire may correspond to several IP packets, so counting frames is not the same as counting packets.

Block Acknowledgement is a control frame that acknowledges many frames at once, improving throughput. It is described in [[Control-Frames]]. The A-MSDU and A-MPDU mechanisms are named in Wireshark as aggregated fields. When measuring capture quality, be aware that a busy network with aggregation produces fewer, larger frames than expected. This matters for the capture planning in [[Capture-Quality]].

Frame ordering also matters. The Order bit indicates that a strict order is required for certain operations. Most normal traffic does not set it. Ignoring it rarely affects basic analysis but can matter in precise protocol research.

Automation of frame analysis is possible with libraries such as Scapy and dpkt. These parse fields into Python objects, letting you build statistics over large captures. When writing such scripts, always validate the frame length before reading fields, because malformed or truncated captures are common. Educational scripts that construct frames must be labelled as such and used only in a lab.

## 7. Common mistakes

The most common mistake is calling every 802.11 unit a packet without distinguishing type and subtype. Saying "a packet was sent" hides whether it was a beacon, a deauthentication frame, or data. Precision matters when diagnosing an attack.

Another mistake is assuming the Frame Check Sequence proves authenticity. It does not; it only detects accidental errors. Cryptographic protection is a separate mechanism.

A third mistake is reading Address fields without checking the DS bits. The same address position means different things in different directions. Always look at Frame Control first.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" dissector and display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- `tcpdump(1)` man page — Tcpdump team, current. https://man7.org/linux/man-pages/man1/tcpdump.1.html. Accessed 2026-11-25.
