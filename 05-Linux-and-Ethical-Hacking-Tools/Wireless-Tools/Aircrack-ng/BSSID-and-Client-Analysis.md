---
title: BSSID and Client Analysis
aliases:
  - Client Analysis in Aircrack-ng
  - Analysing Access Points and Stations
tags:
  - wireless
  - aircrack-ng
  - bssid
  - clients
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BSSID and Client Analysis

> [!info]+ Key idea
>
> Analysing BSSIDs and client addresses tells you which radios exist, which clients are associated, and which network a handshake belongs to. The BSSID, not the name, is the reliable identifier.

## 1. Fundamentals: what to identify

A capture contains many addresses, and distinguishing the roles of those addresses is what makes an analysis trustworthy rather than a guess. The BSSID identifies one access point radio, as described in [[BSSID]]. The client address identifies a station, as described in [[Wireless-Networking]]. The SSID is only a human-readable name and can be copied, as described in [[SSID]]. Analysis begins by separating these identifiers so that every later observation is tied to the correct radio and client.

Airodump-ng displays access points in its upper section and clients in its lower section, as described in [[Airodump-ng]], and learning to read both sections is the practical starting point for analysis. Each client row shows the BSSID it is associated with, which tells you which access point it is talking to. A client shown as not associated is probing for networks, as described in [[Management-Frames]]. In a lab with one access point, the goal is to identify the client associated with your BSSID so that a handshake can be captured or a controlled reconnect triggered against equipment you own.

> [!warning]+ Authorized lab only
>
> Analyse only captures from networks you own or are authorized to assess. Handle addresses as identifiers that belong to real devices, even in a lab with dummy credentials.

## 2. Why the BSSID is the anchor

A name is not a unique identifier. Several access points can advertise the same SSID, including an evil twin, as described in [[Evil-Twin-Linux]]. A dual-band access point has a separate BSSID for each radio, as described in [[Access-Points-Linux]]. Therefore the BSSID is the value that distinguishes transmitters in a capture. Filtering by BSSID with `--bssid` in airodump-ng and `wlan.bssid` in tshark keeps the analysis focused on your own equipment.

```bash
# List distinct BSSIDs and their SSIDs from beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ssid | sort -u

# Filter frames for one access point
tshark -r lab_capture-01.cap -Y 'wlan.bssid == 00:11:22:33:44:55' \
  -T fields -e frame.number -e wlan.fc.type_subtype
```

The sample address must be replaced with the BSSID of your own access point before the command is run. The output depends on the capture and is not reproduced here. If more BSSIDs advertise your SSID than you own, investigate as described in [[Rogue-Access-Points-Linux]], remembering that neighbours may legitimately choose the same name.

### 2.1 Signal strength as a clue

Radiotap metadata reports the signal strength of each frame, as described in [[Packet-Capture-Wireless]]. Comparing the strength of frames claiming the same BSSID can reveal two physical transmitters impersonating one address. An evil twin placed closer to the sensor will be stronger than the real access point, as described in [[Evil-Twin-Linux]]. Signal strength is a clue, not proof, because movement, obstacles, and antenna orientation also change it, so compare several frames rather than one.

## 3. Identifying clients and their state

Clients are identified by their MAC address and by the BSSID they are associated with. A client associated with your BSSID is the one whose handshake you can capture. A client that is probing but unassociated cannot produce a handshake until it associates. Confirm the state with `iw dev wlan0 link` on a managed client, as described in [[Managed-Mode]], or by reading association frames in the capture.

```bash
# List client addresses seen in the capture
tshark -r lab_capture-01.cap -Y 'wlan.fc.type == 2' \
  -T fields -e wlan.sa -e wlan.da | sort -u

# Find association requests and the BSSID they target
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 0' \
  -T fields -e wlan.sa -e wlan.da
```

Association requests reveal which client is trying to join which access point. A client that completes authentication, association, and the handshake is the one relevant to a WPA2 test, because it produced the EAPOL frames the offline tool needs. A client that repeatedly fails may have a wrong password or may be trying to join a different network, as described in [[Management-Frames]].

A modern operating system may use random addresses when probing to protect the device from tracking, as described in [[BSSID]]. A changing client address is therefore normal during scanning and should not be reported as an attack. Once associated, the address is typically stable for that session.

## 4. Internal working: address fields in frames

The 802.11 data frame has up to four address fields whose meaning depends on the To DS and From DS bits, as described in [[Data-Frames]] and [[Wireless-Frames]]. In infrastructure traffic, the BSSID appears as either Address 1 or Address 2 depending on direction, and Address 3 carries the far end of the IP conversation. A tshark query for `wlan.bssid` reads the field that Wireshark has already interpreted using those bits, which is safer than reading a raw address position by hand.

Management frames carry the BSSID as the transmitter address in beacons and probe responses, as described in [[Management-Frames]]. Reading the BSSID from beacons gives the most stable view of which radios are present, because beacons are sent regularly by every access point. Data frames confirm which of those radios a client is actively using.

```mermaid
flowchart TD
    BEACON["Read beacons"] --> AP_LIST["List access point BSSIDs"]
    AP_LIST --> CLIENT["Read client data frames"]
    CLIENT --> MAP["Map each client to its BSSID"]
    MAP --> TARGET["Choose the lab access point"]
    TARGET --> CAPTURE["Filter capture to that BSSID"]
```

The diagram shows the analysis flow. Beacons establish the radios, client frames establish the associations, and the result is a reliable target for filtering. This sequence prevents the common mistake of filtering on a name that may be duplicated.

## 5. Practical: mapping a lab network

The following sequence maps an owned lab access point and one client.

```bash
# Survey and record BSSIDs, channels, and SSIDs
sudo timeout 20 airodump-ng wlan0mon

# List unique BSSIDs advertising the lab SSID
tshark -r lab_survey-01.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid -e radiotap.dbm_ant_signal | sort -u

# List clients associated with the chosen BSSID
tshark -r lab_survey-01.cap -Y 'wlan.bssid == 00:11:22:33:44:55 && wlan.fc.type == 2' \
  -T fields -e wlan.sa | sort -u
```

Replace the sample values with your own. Record the client MAC address for a directed deauthentication, as described in [[Aireplay-ng]], and the BSSID for the capture filter, as described in [[Airodump-ng]]. A complete lab record contains the SSID, BSSID, channel, band, client address, and signal strength of each. This table is the baseline used throughout the lab.

> [!tip]+ Name versus address
>
> If two radios advertise your SSID, use the BSSID of the one you own in every filter. The name can be copied, but your hardware address is the value you can verify physically.

## 6. Security analysis

Mapping BSSIDs and clients is a core monitoring activity because it turns a list of frames into a picture of which radios and devices are actually present. An unexpected BSSID advertising your SSID is a candidate rogue, as described in [[Rogue-Access-Points-Linux]]. A client associated with a BSSID you do not own may have connected to an evil twin, as described in [[Evil-Twin-Linux]]. A client address that changes during probing is normal, while one that changes mid-session is unusual and worth investigating, as described in [[BSSID]].

A capture contains addresses from neighbouring networks unless it is filtered. Restrict file permissions and define a retention period, as described in [[Wireless-Monitoring]]. In a professional report, state which BSSIDs were observed and which were expected, so a reader can judge whether an unexpected one is significant. Do not report a neighbour as an attacker without evidence.

Analysis of a dual-band access point requires care. Each radio has its own BSSID, and a client may move between them, as described in [[6-GHz-Linux]]. A client that disappears from one BSSID and appears on another is roaming, which is normal. Confirm with reassociation frames before treating it as suspicious, as described in [[Management-Frames]].

## 7. Advanced: roaming and baselines

Roaming produces a recognisable pattern: the client disassociates from one BSSID and reassociates with another, often followed by a new four-way handshake, as described in [[Four-Way-Handshake]] and [[PMK]]. In an enterprise with several access points this is routine, as described in [[Access-Points-Linux]]. A monitoring baseline should record which clients normally roam and between which BSSIDs, so that an unusual movement can be identified, as described in [[Wireless-Monitoring]].

For automation, a script can extract BSSID to client mappings from a capture and compare them with an expected list. Validate the address format and treat parsed values as untrusted. Report differences as leads rather than conclusions, because a neighbour with the same name or a roaming client can produce the same observation without any malicious intent. This is a useful building block for a monitoring programme.

Evidence handling matters when addresses are involved. A report should include the exact addresses observed, the time window, and the channel, so another analyst can reproduce the observation. Avoid publishing addresses unnecessarily, because they identify hardware and, indirectly, people. This aligns with the evidence standards in `09-Digital-Forensics/`.

## 8. A worked mapping exercise

The learner runs a short airodump-ng survey on an owned access point and records the displayed BSSID, channel, power, and SSID. If a second network with the same name appears, the learner notes its BSSID and signal strength and checks physically whether it belongs to the lab. This distinction between name and address is the first lesson. A client is then associated with the lab access point, and the learner records its MAC address from the lower section of the display. The table now contains SSID, BSSID, channel, band, and client address.

With these values, the learner uses tshark to confirm that beacons from the chosen BSSID advertise the expected SSID and RSN element, and that data frames from the client address are addressed to that BSSID. This establishes a chain of evidence: the radio exists, the client is associated with it, and the frames belong to the intended network. Only then does the learner start a targeted capture filtered by BSSID as described in [[Airodump-ng]].

After the capture, the learner verifies that the EAPOL frames belong to the same BSSID and client, as described in [[Handshake-Concepts]]. A handshake whose addresses do not match the target is from another network and cannot be used. The learner records each verification step and its result in the lab notes, without inventing any output. This exercise makes the BSSID the anchor of the whole workflow.

## 9. Address randomisation in practice

Many client operating systems use random MAC addresses when probing for networks to prevent tracking, as described in [[BSSID]]. In a capture this appears as many client addresses sending probe requests, each used briefly. This is normal behaviour and should not be reported as many devices or as an attack. Once a client associates, it usually uses a stable address for that session, which is the address relevant to a handshake and to a directed deauthentication, as described in [[Aireplay-ng]].

The practical implication for analysis is that probe requests should not be used to count devices or to identify a specific client. Association and data frames are more reliable because they reflect an active session. In a lab you control the client, so you can record its real address with `iw dev wlan0 link` and match it in the capture, as described in [[Managed-Mode]]. This avoids confusion caused by randomisation.

A related effect is that a client may present a different address after disconnecting and reconnecting. In a capture this looks like two clients, but it may be one device, as described in [[Wireless-Monitoring]]. A report should describe what was observed without over-interpreting it, stating that address randomisation may explain a changing address.

## 10. Multiple access points and roaming

An enterprise network often has several access points sharing one SSID, as described in [[Access-Points-Linux]]. Each has a distinct BSSID, and a client may move between them. A capture that spans several access points will show the client associated with different BSSIDs over time. This is roaming, not an anomaly, provided the access points belong to the same authorised set, as described in [[Management-Frames]].

For a lab with two access points, roaming can be demonstrated by moving an associated client between them and observing the reassociation frames and any new handshake, as described in [[Four-Way-Handshake]]. The analyst should record the sequence of BSSIDs and the timing, which makes the movement visible. This exercise also shows why security settings must be consistent across access points, as described in [[Wireless-Defense-Linux]].

A baseline for a multi-access-point lab records every expected BSSID, its channel, and its typical signal strength at the sensor. A new BSSID is a lead; a new BSSID with the lab SSID and a stronger signal is a stronger lead, as described in [[Rogue-Access-Points-Linux]]. Comparison against the baseline is more reliable than any single observation, as described in [[Wireless-Monitoring]].

## 11. Verifying the security suite with the mapping

Once the target BSSID is known, the analyst should read its RSN information element to confirm the security suite before choosing a workflow, as described in [[Wireless-Encryption-Linux]]. A network advertising PSK with CCMP is a candidate for the offline test; one advertising 802.1X has no shared key to test, as described in [[802.1X-Linux]]; one advertising SAE does not expose an offline verifier, as described in [[WPA3-Limitations]]. The mapping of BSSID to suite therefore determines which analysis is meaningful.

```bash
# Read the RSN element for the target BSSID
tshark -r lab_capture-01.cap -Y 'wlan.bssid == 00:11:22:33:44:55 && wlan.fc.type_subtype == 8' \
  -T fields -e wlan.rsn.akms.type -e wlan.rsn.pairwise -e wlan.rsn.capabilities | sort -u
```

This query returns the authentication and key management suite, the pairwise cipher, and the management frame protection flags for your access point. Record these values in the lab table alongside the channel and client address. A reader of the report can then see exactly why the chosen workflow applied to that network, which is the standard this vault expects.

## 12. Common mistakes

A common mistake is filtering by SSID instead of BSSID. Names are copied trivially, as described in [[SSID]], so addresses are the reliable identifier.

Another mistake is treating a changing client address during probing as an attack. Address randomisation is normal, as described in [[BSSID]].

A third mistake is ignoring the band. A dual-band access point has two BSSIDs, and the client may be on the one you are not observing, which produces a capture with no handshake.

A fourth mistake is using probe requests to count devices. Address randomisation makes those counts unreliable, as described in [[BSSID]].

## References

- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
