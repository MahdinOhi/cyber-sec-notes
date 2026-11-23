---
title: Disassociation Attacks
aliases:
  - Wi-Fi Disassociation
  - 802.11 Disassociation Flood
  - Disassoc Attack
tags:
  - network-security
  - wireless-security
  - denial-of-service
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Disassociation Attacks

> [!info]+ Key idea
>
> A disassociation attack sends forged 802.11 management frames that tear down the association between a client and an access point while leaving the authentication state intact. Because the frame is normally unauthenticated, an attacker in radio range can disconnect clients, generate handshakes, or support an evil twin, much like [[Deauthentication-Attacks]] but at a different point in the connection state machine.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Send disassociation frames only to access points and clients you own, in an isolated lab, or analyse a prepared capture. Never disassociate third-party or public-network clients. See [[Deauthentication-Attacks]] for the related attack and [[Management-Frame-Attacks]] for the broader class.

## 1. What disassociation is

Association is the 802.11 state in which an access point has accepted a client and maintains a mapping (an Association ID, or AID) for it. Disassociation is the normal management procedure that ends that mapping. It is distinct from deauthentication:

- Deauthentication ends the authentication state as well, returning the client to the unauthenticated, unassociated state.
- Disassociation ends only the association, returning the client to the authenticated but unassociated state. In practice the client immediately tries to reassociate or reauthenticate, so the user experience is similar.

Both procedures are defined in IEEE 802.11 as management frame exchanges and both are unauthenticated unless [[Protected-Management-Frames]] is active. Consequently both are abused in much the same way. Understanding the state difference matters for reading captures: after a disassociation you may see Reassociation Request/Response frames (subtypes 2 and 3), whereas after a deauthentication you see Authentication (subtype 11) followed by Association (subtype 0).

## 2. Prerequisites and related notes

Read [[IEEE-802.11-Architecture]], [[Wireless-Association]], [[Wireless-Authentication]], [[Wireless-Management-Frames]], [[Deauthentication-Attacks]], and [[Protected-Management-Frames]] first. Frame injection and a correct channel are required, exactly as for deauthentication.

## 3. Frame structure — IEEE 802.11 Disassociation

The Disassociation frame is a management frame, type 0, subtype 10 (binary 1010).

| Field | Size | Value and meaning |
|---|---|---|
| Frame Control — Type | 2 bits | 00 (management) |
| Frame Control — Subtype | 4 bits | 1010 (10 = Disassociation) |
| Duration | 2 octets | Usually 0 |
| Address 1 (`wlan.da`) | 6 octets | Receiver: client MAC or AP BSSID |
| Address 2 (`wlan.sa`) | 6 octets | Transmitter: claimed sender, spoofable |
| Address 3 (`wlan.bssid`) | 6 octets | BSSID of the current BSS |
| Sequence Control | 2 octets | Fragment and sequence numbers |
| Reason Code | 2 octets | Stated reason for leaving |
| FCS | 4 octets | Frame check sequence |

Reason Codes commonly seen in disassociation frames:

| Reason Code | Meaning in this context |
|---|---|
| 1 | Unspecified reason |
| 4 | Disassociated due to inactivity |
| 5 | AP unable to handle all currently associated STAs |
| 6 | Class 2 frame received from a non-authenticated STA |
| 7 | Class 3 frame received from a non-associated STA |
| 8 | Sending STA is leaving the BSS |
| 9 | STA requesting reassociation with a different BSSID |

The frame body is again just two octets. There is no integrity protection in a baseline WPA2 network, so the receiver accepts the claimed `wlan.sa` at face value. This is the security weakness, identical in nature to the deauthentication weakness but occurring one state earlier.

## 4. Connection states and normal versus abnormal behaviour

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated
    Unauthenticated --> Authenticated: Authentication (subtype 11)
    Authenticated --> Associated: Association (subtype 0)
    Associated --> Authenticated: Disassociation (subtype 10)
    Authenticated --> Unauthenticated: Deauthentication (subtype 12)
    Associated --> Unauthenticated: Deauthentication (subtype 12)
    Associated --> Associated: Reassociation (subtype 2/3)
```

Normal behaviour: a client that roams to another AP sends a disassociation with reason 8; an AP that is overloaded may disassociate a client with reason 5. These are infrequent, single events followed by an orderly reassociation.

Abnormal behaviour: a rapid series of disassociation frames aimed at one client or at the broadcast address, often with reason 1, accompanied by repeated Reassociation Requests and fresh [[WPA2]] four-way handshakes. A flood aimed at all clients is a denial-of-service technique covered in [[Wireless-Denial-of-Service]].

## 5. Attack mechanism and prerequisites

The attacker sets a monitor/injection-capable adapter to the target channel and sends Disassociation frames with Address 1 set to the victim client and Address 2 set to the AP's BSSID (or the reverse, to attack the AP's view of the client). The victim clears its association and immediately attempts to reassociate. The attacker can then:

- repeat the frames to keep the client in a loop (denial of service);
- capture the resulting Reassociation and EAPOL handshake frames for [[Wireless-Password-Attacks]];
- use the disruption to steer the client toward an [[Evil-Twin-Attacks|evil twin]] that offers a stronger signal.

Prerequisites: radio proximity to both client and AP, a driver supporting monitor mode and injection, the exact channel, and knowledge of the client and BSSID MAC addresses from [[Wireless-Reconnaissance]]. Root cause: the same as for deauthentication — management frames are trusted without cryptographic proof of origin.

## 6. Security weakness and impact

The weakness is the unauthenticated management plane of baseline 802.11. [[Protected-Management-Frames]] (802.11w) protects disassociation frames as well as deauthentication frames, using a integrity key established in the handshake. A client and AP that both require PMF will reject unprotected disassociation frames.

Impact includes loss of connectivity for individual clients or whole BSSs, handshake generation that assists offline password attacks, and enablement of client-steering attacks. The effect is usually shorter-lived than deauthentication because the authentication state remains, but in practice repeated disassociation is equally disruptive.

From a detection-engineering view, disassociation deserves its own counter. A WIDS should record subtype-10 frames per BSSID over a ten-second window and alert when the count exceeds the baseline established in [[Wireless-Reconnaissance]]. Because IEEE 802.11w protects disassociation with an integrity check derived from the pairwise key, a PMF-enforced network gives you a second signal: any unprotected subtype-10 frame reaching the client is by definition suspect. Beacons and probe frames are not protected by PMF, however, so AP impersonation still requires inventory and signal-strength correlation.

## 7. Detection methods

Kismet can raise disassociation-flood style alerts when many subtype-10 frames are observed in a short interval; thresholds and alert names are configurable and version-dependent (see References). As with all wireless detection, sensors must be in monitor mode and on the right channel — a client in managed mode never reports these frames.

Wireshark filters applied to your own capture:

```text
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 10
wlan.fc.subtype == 10 && wlan.sa == 00:11:22:33:44:55
wlan.fc.subtype == 10 && wlan.da == aa:bb:cc:dd:ee:ff
wlan.ssid == "LabNet"
wlan.fc.type == 0 && wlan.fc.subtype == 2
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

The first two filters select management frames and then disassociation specifically. Using `wlan.sa` and `wlan.da` lets you check whether the claimed sender matches your AP and whether one victim is targeted. `wlan.ssid` provides the network context. The final filter shows Reassociation Requests (subtype 2); a spike of those immediately after disassociation frames is a strong correlated signal. The added deauthentication filter (subtype 12) lets you compare both teardown frame types: deauthentication clears authentication state, while disassociation clears only association. Compare the RF signal strength of the forged frames with the genuine AP's beacons: a mismatch indicates a transmitter at a different location.

## 8. Prevention and mitigation

- Enable and require [[Protected-Management-Frames]] on both AP and clients; prefer [[WPA3-Personal]] or [[WPA3-Enterprise]], where PMF is required.
- Deploy a WIDS with disassociation-rate monitoring ([[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]]).
- Reduce RF footprint and use directional antennas where appropriate so fewer potential attackers are in range.
- Use [[WPA2-Enterprise]] with validated server certificates so clients resist rogue infrastructure.
- Maintain an AP inventory and alert on management frames whose claimed source is an unexpected BSSID.

Mitigation after detection: locate the transmitter with multiple sensors, remove it if it is on your premises, move clients to a PMF-enforced SSID, and review captures for handshake theft. Do not attempt to jam or disrupt equipment you do not own.

## 9. Defensive detection and mitigation exercise

Objective: produce disassociation frames against your own lab client, detect the pattern, then verify PMF stops the effect.

1. Configure your lab AP with SSID `LabNet`, channel 6, WPA2-Personal and passphrase `Lab-Only-Password-123`. Associate one of your own clients and confirm via `wlan.fc.type == 0 && wlan.fc.subtype == 0` that it is associated.
2. Capture on a monitor-mode adapter locked to channel 6: `sudo tshark -i wlan0mon -w /tmp/lab-disassoc.pcapng`.
3. Using your own injection-capable adapter, send a short burst of Disassociation frames to your client's MAC with the AP's BSSID as source and reason code 1. Keep the burst small and fully within your lab.
4. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 10`; confirm the frames and note `wlan.sa`, `wlan.da`, and `wlan.reason_code`. Then apply `wlan.fc.type == 0 && wlan.fc.subtype == 2` and observe the reassociation attempt that follows.
5. In Kismet, check for a disassociation-flood alert; tune the threshold if necessary and repeat the burst.
6. Mitigate: switch the AP and client to WPA3-Personal (PMF required) or enable 802.11w with PMF required. Repeat the burst and confirm that the client remains connected even though your sniffer still records the unprotected subtype-10 frames.

Verification: show a capture with the disassociation spike and subsequent reassociation, and a second capture after PMF where connectivity persists. Cleanup: stop capture and injection, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore settings.

## 10. Limitations and current practice

Disassociation does not by itself reveal traffic; it is a disruption and handshake-generation tool. A PMF-enabled network that only "supports" but does not "require" PMF may still accept unprotected frames from legacy clients, so the configuration must explicitly require protection where the client fleet allows it. Modern 802.11be/6 GHz networks require PMF, which is steadily reducing the available attack surface. Until legacy devices are retired, WIDS monitoring remains necessary.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Network Denial of Service, Technique T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
