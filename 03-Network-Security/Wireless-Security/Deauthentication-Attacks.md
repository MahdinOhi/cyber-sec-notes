---
title: Deauthentication Attacks
aliases:
  - Wi-Fi Deauth
  - 802.11 Deauthentication Flood
  - Deauth Attack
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

# Deauthentication Attacks

> [!info]+ Key idea
>
> A deauthentication attack sends forged 802.11 management frames that tell a client it has been disconnected from its access point. Because these frames are normally unauthenticated, a radio in range can impersonate the AP or the client and force a disconnection, which is then used for denial of service, handshake capture, or moving clients to an evil twin.

> [!warning]+ Authorized use only — own AP, own clients, prepared captures
>
> Never deauthenticate a client, AP, or network you do not own. Deauthentication of third-party devices is illegal in most jurisdictions and can disrupt safety-relevant communications. All injection and capture in this note is confined to your own AP and your own client devices in an isolated lab, or to a prepared packet capture. See also [[Disassociation-Attacks]] for the closely related frame.

## 1. Definition and purpose

Deauthentication is a normal 802.11 management procedure: either the station (client) or the access point can send a Deauthentication frame to terminate the authentication state. Once authenticated but not associated, a client cannot exchange data frames. The attack abuses this legitimate procedure by forging the frame with a spoofed source address.

Why attackers use it:

- Denial of service: repeatedly deauthenticating a client prevents it from staying connected (see [[Wireless-Denial-of-Service]]).
- Handshake capture: after being disconnected, a client reconnects and performs the four-way handshake. An attacker who knows the password (or wants offline guesses) captures that handshake for [[Wireless-Password-Attacks]] with tools such as [[Aircrack-ng]] or [[hcxtools]].
- Client steering: disconnect a client from the real AP so it reconnects to an [[Evil-Twin-Attacks|evil twin]] with a stronger signal.
- Man-in-the-middle setup: break the current link so the client re-associates through attacker-controlled infrastructure (see [[Wireless-MITM]]).

## 2. Prerequisites and related notes

Read [[Wireless-Management-Frames]], [[Wireless-Authentication]], [[Wireless-Association]], [[Protected-Management-Frames]], [[Disassociation-Attacks]], and [[Management-Frame-Attacks]] first. An adapter with monitor mode and frame injection is required; ordinary managed-mode clients cannot send such frames.

## 3. Frame structure — IEEE 802.11 Deauthentication

The Deauthentication frame is a management frame, type 0, subtype 12.

| Field | Size | Value and meaning |
|---|---|---|
| Frame Control — Protocol Version | 2 bits | 00 |
| Frame Control — Type | 2 bits | 00 (management) |
| Frame Control — Subtype | 4 bits | 1100 (12 = Deauthentication) |
| Duration | 2 octets | Typically 0 |
| Address 1 (Receiver, `wlan.da`) | 6 octets | Target: client MAC (AP-originated) or AP BSSID (client-originated) |
| Address 2 (Transmitter, `wlan.sa`) | 6 octets | Sender: AP BSSID or client MAC — the field attackers spoof |
| Address 3 (`wlan.bssid`) | 6 octets | BSSID of the current basic service set |
| Sequence Control | 2 octets | Fragment and sequence number |
| Reason Code (frame body) | 2 octets | Explanation, see table below |
| FCS | 4 octets | Frame check sequence, recomputed by the adapter |

Well-known Reason Codes from IEEE 802.11:

| Reason Code | Meaning |
|---|---|
| 1 | Unspecified reason |
| 2 | Previous authentication no longer valid |
| 3 | Sending STA is leaving the ESS or IBSS |
| 4 | Disassociated due to inactivity |
| 5 | AP unable to handle all currently associated STAs |
| 6 | Class 2 frame received from a non-authenticated STA |
| 7 | Class 3 frame received from a non-associated STA |
| 8 | Sending STA is leaving the BSS |

The body is only two octets, and the frame is small. There is no Message Integrity Check, no sequence challenge, and no signature in a network without [[Protected-Management-Frames]]. That is the entire security weakness: the receiver trusts the source address in `wlan.sa` and the reason code without proof.

## 4. Normal versus abnormal behaviour

Normal: a client that roams or powers down sends a single Deauthentication frame with reason code 3 or 8; an AP that reboots may deauthenticate all clients once with reason code 2. Such events are rare and isolated.

Abnormal: a burst of Deauthentication frames, often with reason code 1, 2, or 7, addressed to one or many clients, with `wlan.sa` equal to the AP's BSSID but arriving with impossible timing, low sequence numbers, or from a transmitter whose RF location does not match the AP. Attacks may be directed at one client (targeted) or sent to the broadcast address to disconnect every client (a deauth flood).

The abnormal signatures a defender can use are therefore: rate, source identity mismatch, and reason code distribution. No single frame is conclusive.

## 5. Attack mechanism

The attacker puts a wireless adapter into monitor mode with injection support, sets it to the exact channel of the target BSS, and crafts Deauthentication frames with Address 1 set to the victim client and Address 2 set to the AP's BSSID. The victim's driver accepts the frame as if it came from the AP, clears its authentication state, and begins reconnection. Repeating the frame keeps the client in a reconnect loop.

Two prerequisites are essential:

- Monitor mode plus injection: managed mode rejects raw frames and requires association. Monitor mode exposes all frames and the injection path lets the tool transmit the crafted frame with a chosen source address.
- Correct channel: an 802.11 radio hears and transmits on one channel at a time. If the attacker's adapter is on channel 1 while the AP is on channel 6, the forged frames will not reach the client. This is the most common practical failure.

```mermaid
sequenceDiagram
    participant A as Attacker (monitor + injection, correct channel)
    participant C as Lab client (owned)
    participant R as Lab AP (owned)
    R->>C: Beacon + normal data on channel 6
    A->>C: Forged Deauthentication, SA = AP BSSID, Reason = 2
    Note over C: Client believes AP ended authentication
    C->>R: (state cleared, data stops)
    A->>C: Forged Deauthentication (repeated)
    C->>R: Probe Request / Authentication Request
    R->>C: Authentication Response / Association Response
    C->>R: EAPOL message 1/4
    R->>C: EAPOL message 2/4
    Note over A: Attacker captures handshake, then repeats deauth
    A->>C: Forged Deauthentication again
    Note over R,C: WIDS counts many subtype-12 frames in seconds
```

The diagram shows why deauthentication is often a preparatory step. The forged frame (first arrow from the attacker) causes the client to restart the handshake, which the attacker can observe. The final arrow indicates the loop: repeating the attack denies service or repeatedly generates fresh handshakes. Everything after the client clears state is normal protocol behaviour, which is why detection must focus on the forged frames themselves.

## 6. Security weakness and impact

Root cause: management frames in baseline 802.11 are unauthenticated. A receiver cannot cryptographically verify that the Deauthentication frame really came from its AP. [[Protected-Management-Frames]] (PMF, standardised in IEEE 802.11w) fixes this for deauthentication and a small set of other management frames by adding a integrity check using a management key derived during the handshake. PMF is mandatory in WPA3 and optional in WPA2; both client and AP must support it and the network must be configured to require it for the protection to be effective.

Impact:

- Availability: a client can be kept offline or suffer repeated interruptions.
- Confidentiality preparation: handshake capture enables offline password guessing ([[Wireless-Password-Attacks]]).
- Integrity: combined with an evil twin, the client can be steered to attacker-controlled infrastructure and exposed to a [[Wireless-MITM]].
- Operational: support teams face "Wi-Fi keeps dropping" tickets with no obvious cause.

Limitations of the attack: it requires radio proximity and correct channel; it cannot decrypt traffic by itself; and PMF-capable networks that require protected management frames reject the forged frames. WPA3's use of SAE also means that a captured handshake cannot be attacked with a simple offline dictionary in the same way as WPA2-Personal.

## 7. Detection methods

A wireless IDS watches for anomalous deauthentication rates. Kismet, running on a monitor-mode adapter, can raise a deauthentication-flood style alert when many subtype-12 frames arrive in a short window; Kismet's alert rules allow thresholds to be tuned, and the exact alert names should be checked against the installed version (see References).

Wireshark display filters applied to your own lab capture:

```text
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.fc.subtype == 12 && wlan.sa == 00:11:22:33:44:55
wlan.fc.subtype == 12 && wlan.da == aa:bb:cc:dd:ee:ff
wlan.ssid == "LabNet"
wlan.fc.retry == 1
wlan.reason_code == 2
```

Explain the filters: `wlan.fc.type == 0` is every management frame; adding `wlan.fc.subtype == 12` isolates deauthentication. The `wlan.sa` filter checks whether the claimed transmitter is your AP's BSSID; a forged frame has the right address but an implausible RF signature and sequence behaviour. The `wlan.da` filter focuses on frames aimed at one victim. `wlan.ssid` confirms the network context. `wlan.fc.retry == 1` can reveal retransmission patterns; `wlan.reason_code` groups frames by the stated reason, and a flood with reason 1 or 2 is suspicious.

Monitor mode is required for detection too: a normal client never sees management frames not addressed to it, and it cannot report them to the IDS. Place sensors on all channels used by your WLAN, or use multiple adapters locked to individual channels, because a hopping sensor can miss short bursts. Correlate the frame count with signal strength: a "deauthentication from your AP" whose measured signal is far stronger or weaker than the AP's beacons is a strong indicator of spoofing.

## 8. Prevention and mitigation

- Enable and require [[Protected-Management-Frames]] on both AP and clients; this is the direct protocol fix.
- Prefer [[WPA3-Personal]] or [[WPA3-Enterprise]], where PMF is required.
- Run a WIDS with deauthentication-flood detection ([[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]]).
- Use 5 GHz or 6 GHz where possible, and reduce transmit power and physical leakage so your signal does not extend far beyond your area — this reduces the pool of possible attackers but is not a real fix.
- Keep client drivers updated; some drivers ignore deauthentication frames under certain conditions, though this is not a standards-based guarantee.

Mitigation while an attack is in progress: identify the source by RF location using multiple sensors, remove the source if it is inside your premises, and move clients to a protected SSID. Do not attempt to interfere with a transmitter outside your control.

## 9. Defensive detection and mitigation exercise

Objective: generate deauthentication frames against your own AP and client, detect them, then enable PMF and verify the attack stops working. All equipment is yours.

1. Configure your lab AP: SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`. Associate one of your own clients.
2. Start a capture on a monitor-mode adapter locked to channel 6: `sudo tshark -i wlan0mon -w /tmp/lab-deauth.pcapng`.
3. From your second, attacker-style adapter (also in monitor mode with injection and on channel 6), send a short burst of Deauthentication frames addressed to your client's MAC with the AP's BSSID as source. Use a tool such as [[Bettercap]] or the aircrack-ng suite, and limit it to a few frames. Before running, confirm the client and AP are both yours.
4. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 12`. Confirm the forged frames appear with the AP's `wlan.sa` and your client's `wlan.da`. Note the reason codes.
5. Observe the client's reconnection and the `eapol` handshake frames it generates. This is the detection evidence: a deauth spike followed by a handshake spike.
6. In Kismet, verify that a deauthentication-related alert appears when the burst begins; if not, lower the alert threshold in the Kismet alert configuration and repeat.
7. Mitigate: reconfigure the AP to WPA3-Personal (or enable 802.11w with PMF required in WPA2) and update the client to support PMF. Repeat the burst. With PMF required, the client should ignore the unprotected forged frames; verify the `wlan.fc.subtype == 12` frames are still visible to the sniffer but no longer cause disconnection.

Verification: capture evidence of the forged frames, the client's reaction before PMF, and continued connectivity after PMF. Cleanup: stop the injection tool and capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore AP settings.

## 10. Limitations and current practice

Deauthentication requires proximity, correct channel, and a driver that supports injection; success varies with hardware and distance. Some clients deliberately ignore repeated deauthentications. PMF is effective only when both sides negotiate and require it; an AP configured for "optional" PMF still accepts unprotected frames from a client that does not use it. Enterprise deployments therefore combine PMF, WPA3, and WIDS monitoring. Detection engineering should track deauthentication rate per BSSID and per client over sliding windows, and correlate with beacon signal levels, rather than alerting on any single frame.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Bettercap Documentation](https://www.bettercap.org/docs/) — Bettercap Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Network Denial of Service, Technique T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
