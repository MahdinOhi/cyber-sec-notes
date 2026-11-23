---
title: Wireless Management Frames
aliases:
  - 802.11 Management Frames
  - WLAN Frame Structure
tags:
  - network-security
  - wireless
  - 80211
  - packet-structure
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Management Frames

> [!info]+ Key idea
>
> IEEE 802.11 defines management, control, and data frames. Management frames discover networks and manage associations, control frames manage the radio medium, and data frames carry payloads. Most management frames are unauthenticated by default, which is why Protected Management Frames were added.

---

## 1. Why frame structure matters for security

Every wireless attack and defence ultimately operates on frames. Understanding the Frame Control field tells you what kind of frame you are looking at; understanding information elements tells you what security a network advertises; understanding the Protected Frame bit tells you whether a frame is encrypted. This note gives the structures you need, based on IEEE 802.11.

> [!note]+ Source of the structures
>
> The field layouts below follow IEEE Std 802.11-2020. The standard is the authoritative source; when a vendor tool displays a slightly different label, trust the standard's field positions.

---

## 2. The general MAC frame format

All 802.11 frames share a common header skeleton, though some fields are optional depending on frame type.

| Field | Size | Present in |
|---|---|---|
| Frame Control | 2 octets | All frames |
| Duration/ID | 2 octets | All frames |
| Address 1 | 6 octets | All frames |
| Address 2 | 6 octets | All frames except some control frames |
| Address 3 | 6 octets | Management and data frames |
| Sequence Control | 2 octets | Management and data frames |
| Address 4 | 6 octets | Data frames only, optional |
| QoS Control | 2 octets | QoS data frames |
| HT Control | 4 octets | Optional, when HT/VHT/HE features are used |
| Frame Body | Variable | Management and data frames; usually empty in control frames |
| FCS | 4 octets | All frames |

The Frame Check Sequence (FCS) is a CRC that detects transmission errors, not a security feature. An attacker can compute a valid FCS for a forged frame.

### Frame Control field

| Subfield | Bits | Meaning |
|---|---|---|
| Protocol Version | 2 | Always 0 for current 802.11 |
| Type | 2 | 00 management, 01 control, 10 data, 11 extension |
| Subtype | 4 | Specific frame within the type |
| To DS | 1 | Frame is going toward the distribution system |
| From DS | 1 | Frame is coming from the distribution system |
| More Fragments | 1 | More fragments of this frame follow |
| Retry | 1 | This is a retransmission |
| Power Management | 1 | Indicates the sender's power state |
| More Data | 1 | More frames are buffered for the recipient |
| Protected Frame | 1 | Frame Body is protected by a cryptographic algorithm |
| Order | 1 | Frames must be processed in strict order |

The Protected Frame bit (sometimes called the WEP bit in older documentation) is set when the frame body has been encrypted. In data frames it means CCMP, GCMP, or TKIP protection. Without PMF, management frames never carry this bit; with PMF, a subset of management frames are protected and the bit is set.

### Address interpretation

The meaning of Address 1 through Address 4 depends on the To DS and From DS bits.

| To DS | From DS | Address 1 | Address 2 | Address 3 | Address 4 |
|---|---|---|---|---|---|
| 0 | 0 | Destination (DA) | Source (SA) | BSSID | Not present |
| 1 | 0 | BSSID | Source (SA) | Destination (DA) | Not present |
| 0 | 1 | Destination (DA) | BSSID | Source (SA) | Not present |
| 1 | 1 | Receiver (RA) | Transmitter (TA) | Destination (DA) | Source (SA) |

This table explains how an AP bridges frames. A client sending to the AP uses To DS = 1, so Address 1 is the BSSID and Address 3 is the final destination on the wired network. A frame from the AP to a client uses From DS = 1.

---

## 3. Management frames

Management frames have Type = 00. Common subtypes are:

| Subtype value | Management frame |
|---|---|
| 0000 | Association Request |
| 0001 | Association Response |
| 0010 | Reassociation Request |
| 0011 | Reassociation Response |
| 0100 | Probe Request |
| 0101 | Probe Response |
| 1000 | Beacon |
| 1010 | Disassociation |
| 1011 | Authentication |
| 1100 | Deauthentication |
| 1101 | Action |
| 1110 | Action No ACK |

Management frame bodies contain a fixed part followed by information elements. For a Beacon frame the fixed part is:

| Field | Size | Purpose |
|---|---|---|
| Timestamp | 8 octets | Used by clients to synchronise |
| Beacon Interval | 2 octets | Time between beacons, in time units (1 TU = 1024 microseconds) |
| Capability Information | 2 octets | Network capabilities |
| Information elements | Variable | SSID, rates, channel, RSN, and others |

### Capability Information field

| Bit | Name | Meaning |
|---|---|---|
| 0 | ESS | Infrastructure network (an AP is present) |
| 1 | IBSS | Ad-hoc network |
| 2 | CFPollable | Can participate in contention-free polling |
| 3 | CFPollRequest | Requests contention-free polling |
| 4 | Privacy | Encryption is required in this BSS |
| 5 | Short Preamble | Short preamble supported |
| 6 | PBCC | Packet Binary Convolutional Coding supported |
| 7 | Channel Agility | Channel agility supported |
| 8 | Spectrum Management | Spectrum management supported |
| 9 | QoS | Quality of service supported |
| 10 | APSD | Automatic Power Save Delivery supported |
| 11 | DSSS-OFDM | DSSS-OFDM supported |

Bits beyond 11 are reserved in the general field. Management-frame protection capabilities are advertised in the RSN Capabilities subfield of the RSN element, not here.

### Information elements

Every information element (IE) uses a Type-Length-Value format:

| Field | Size | Purpose |
|---|---|---|
| Element ID | 1 octet | Identifies the element type |
| Length | 1 octet | Length of the value field in octets |
| Value | Variable | Element-specific data |

Important elements:

| Element ID | Name | Purpose |
|---|---|---|
| 0 | SSID | Network name, 0-32 octets |
| 1 | Supported Rates | Data rates supported |
| 3 | DS Parameter Set | Current channel number |
| 5 | Traffic Indication Map (TIM) | Power-save buffer information |
| 48 | RSN | Security suites and capabilities (WPA2/WPA3) |
| 221 | Vendor Specific | Used for WPA (Microsoft OUI) and WPS |

The SSID element (ID 0) is the one you saw in [[SSID-and-BSSID]]: a 1-octet ID, a 1-octet length, and the name. The DS Parameter Set (ID 3) carries the channel as a single octet.

### The RSN information element

The RSN IE (element ID 48) is the most security-relevant element. It advertises exactly what a network supports.

| Field | Size | Purpose |
|---|---|---|
| Element ID | 1 octet | 48 |
| Length | 1 octet | Length of following fields |
| Version | 2 octets | RSN version, normally 1 |
| Group Data Cipher Suite | 4 octets | Cipher for multicast and broadcast |
| Pairwise Cipher Suite Count | 2 octets | Number of pairwise ciphers listed |
| Pairwise Cipher Suite List | 4 x count octets | Supported pairwise ciphers |
| AKM Suite Count | 2 octets | Number of key management suites listed |
| AKM Suite List | 4 x count octets | Supported key management suites |
| RSN Capabilities | 2 octets | Includes PMF required and PMF capable bits |
| PMKID Count | 2 octets | Optional, number of cached PMKIDs |
| PMKID List | 16 x count octets | Optional, cached PMK identifiers |
| Group Management Cipher Suite | 4 octets | Present when management frame protection is used |

Each cipher or AKM suite selector is 4 octets: a 3-octet OUI followed by a 1-octet suite type. The OUI `00-0F-AC` identifies IEEE 802.11-defined suites. Well-known selectors include:

- `00-0F-AC:4` — CCMP (AES-CCMP).
- `00-0F-AC:2` — PSK key management (WPA2-Personal).
- `00-0F-AC:8` — SAE key management (WPA3-Personal).
- `00-0F-AC:1` — 802.1X key management (enterprise).
- `00-0F-AC:18` — OWE key management (RFC 8110).
- `00-0F-AC:12` — SUITE-B-192 key management (WPA3-Enterprise 192-bit mode).

> [!note]+ Suite registry
>
> The complete registry of cipher and AKM selectors is maintained by IEEE and referenced by the Wi-Fi Alliance. The values listed above are the ones used in this module; consult the current IEEE 802.11 document or the Wi-Fi Alliance AKM/Cipher documentation when working with newer suites.

The RSN Capabilities field contains, among other bits, a Management Frame Protection Required bit and a Management Frame Protection Capable bit. Reading these two bits tells you whether PMF is mandatory, optional, or absent on a network.

---

## 4. Control frames

Control frames have Type = 01. They manage access to the medium and are not encrypted.

| Subtype value | Control frame | Purpose |
|---|---|---|
| 1010 | PS-Poll | A power-saving client requests a buffered frame |
| 1011 | RTS | Reserves the medium before a long transmission |
| 1100 | CTS | Grants permission to transmit; also used for protection |
| 1101 | ACK | Acknowledges successful receipt |
| 1110 | CF-End | Ends a contention-free period |
| 1111 | CF-End + CF-Ack | Ends a contention-free period and acknowledges |
| 1000 | Block Ack Request | Requests a block acknowledgement |
| 1001 | Block Ack | Acknowledges multiple frames at once |

A typical control frame has a short header: Frame Control (2), Duration (2), Address 1 (6), and FCS (4). RTS and CTS also carry Address 2. Because control frames are unauthenticated, an attacker can forge ACK frames to make a sender believe a frame was delivered, or forge RTS/CTS to manipulate the medium. These are denial-of-service techniques discussed in later modules.

---

## 5. Data frames

Data frames have Type = 10 and carry upper-layer payloads such as IP packets. Their header includes Addresses 1-3, Sequence Control, and optionally Address 4, QoS Control, and HT Control. The address meanings follow the To DS / From DS table above.

Common data subtypes include Data (0000), Null Function (0100, no frame body), QoS Data (1000), and QoS Null (1100). QoS data frames carry a QoS Control field that identifies a traffic category, which is how voice and video traffic get priority.

The Frame Body of a data frame on a secured network is encrypted and includes:

- A CCMP, GCMP, or TKIP header (for example, an 8-octet CCMP header containing the Packet Number and Key ID).
- The encrypted payload.
- A Message Integrity Code (MIC), for example 8 octets for CCMP or 16 octets for GCMP.

The 802.11 MAC header is not encrypted, because intermediate devices need to read addresses. However, CCMP protects selected header fields by including them in the integrity calculation, so an attacker cannot change them without detection.

---

## 6. Management frame protection

IEEE 802.11w (Protected Management Frames, PMF) protects a subset of management frames: Disassociation, Deauthentication, and Action frames. It uses CCMP with a separate integrity key derived from the PMK, and adds a Management MIC information element plus a sequence number to protect against replay.

PMF has three modes:

- Disabled: no protection.
- Capable (optional, `ieee80211w=1` in hostapd): protection is used if both sides support it, but a client may still connect without it.
- Required (mandatory, `ieee80211w=2`): clients that do not support PMF cannot associate. WPA3 requires this mode.

Without PMF, a deauthentication frame is a few unauthenticated octets that any device in range can forge. With PMF required, an attacker needs the pairwise or group key to forge such a frame, which they do not have. See [[Protected-Management-Frames]].

---

## 7. Capturing and filtering frames in a lab

Capture management frames from your own AP in monitor mode:

```bash
# Warning: putting an interface into monitor mode briefly disconnects it from its AP.
# Use a dedicated lab interface.
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up

# Capture only management frames into a file
sudo tcpdump -i wlan0 -s 0 -w /tmp/lab-mgmt.pcap type mgt

# Restore managed mode after the capture
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

`tcpdump` with `type mgt` captures management frames only. The `-s 0` flag captures the full frame rather than a truncated snapshot, and `-w` writes a pcap file for later analysis. Press Ctrl-C to stop.

Useful Wireshark display filters:

```text
wlan.fc.type==0                     # all management frames
wlan.fc.type==1                     # all control frames
wlan.fc.type==2                     # all data frames
wlan.fc.type_subtype==0x08          # beacons
wlan.fc.type_subtype==0x0c          # deauthentication
wlan.fc.type_subtype==0x0b          # authentication
wlan.fc.type_subtype==0x00          # association request
wlan.fc.type_subtype==0x01          # association response
wlan.fc.type==0 && wlan.fc.protected==1   # protected management frames
wlan.ssid == "Lab-AP"               # frames for your own SSID
wlan.bssid == 00:11:22:33:44:01     # frames for your own BSS
eapol                               # EAPOL key frames (handshake)
```

`wlan.fc.type==0` is the exact filter equivalent to `tcpdump type mgt`. The `wlan.fc.protected==1` filter with `wlan.fc.type==0` shows PMF-protected management frames if your capture includes them. TShark equivalents use the same expression syntax with `tshark -Y 'wlan.fc.type==0' -r /tmp/lab-mgmt.pcap`.

> [!warning]+ Capture only your own frames
>
> Monitor mode receives every frame on the channel, including frames from networks you do not own. When analysing, filter to your own SSID or BSSID and do not inspect or retain third-party traffic. Store captures locally and delete them after the lab.

---

## 8. Summary

The 802.11 MAC frame has a 2-octet Frame Control field whose Type and Subtype bits identify management, control, and data frames. Management frames carry Capability Information and information elements such as SSID (ID 0) and RSN (ID 48), which advertise the security suite. The To DS and From DS bits determine how addresses are interpreted. Control and most management frames are unauthenticated; PMF adds protection for a subset of management frames. These structures are the basis for all wireless analysis.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [IEEE Std 802.11w-2009: Protected Management Frames](https://standards.ieee.org/ieee/802.11w/6528/) — IEEE, 2009. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Protected Access security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
