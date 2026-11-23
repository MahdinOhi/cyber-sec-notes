---
title: Evil Twin Attacks
aliases:
  - Evil Twin AP
  - SSID Spoofing Attack
  - Wi-Fi Impersonation
tags:
  - network-security
  - wireless-security
  - impersonation
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Evil Twin Attacks

> [!info]+ Key idea
>
> An evil twin is a fake access point that advertises the same SSID as a legitimate network so that clients connect to the attacker instead of the real AP. Because client devices normally choose a familiar network name automatically, the fake AP can intercept traffic, harvest credentials, or downgrade security without the user noticing.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Build and test evil twins only against access points and client devices you own, in an isolated lab. Never clone the SSID of a nearby, public, or third-party network. Never deauthenticate clients you do not own to push them onto your AP. The deauthentication step shown below is described for understanding and must only be performed against your own lab clients.

## 1. What an evil twin is

An evil twin (a rogue AP impersonating a legitimate network name) is a specific form of [[Rogue-Access-Points|rogue AP]] that targets client trust rather than network perimeter access. The attacker configures a wireless interface with the same SSID (Service Set Identifier, the human-readable network name) as a network the victim already knows, then broadcasts it with a stronger signal. A client that has "remembered" that SSID will often associate automatically with whichever AP offering that name looks best.

Evil twins exist because 802.11 association is one-sided in its trust model. The client proves it knows the network password during the [[WPA2]] four-way handshake, but the AP's identity is not cryptographically bound to the SSID in personal mode. With [[WPA2-Personal]], anyone who knows the pre-shared key can run an AP with the same name. Enterprise 802.1X with [[IEEE-802.1X]] and proper certificate validation is the main defence, which is why [[WPA2-Enterprise]] and [[WPA3-Enterprise]] are recommended for organisations.

Two goals are common:

- Credential and traffic capture: the victim associates, and the attacker observes DNS queries, unencrypted HTTP, or a captive portal that asks for credentials (see [[Captive-Portal-Abuse]]).
- Downgrade: the fake AP offers weaker security (for example WPA2-Personal instead of WPA3-Enterprise), hoping the client will accept it. [[WPA3]] and [[Protected-Management-Frames]] reduce this risk.

## 2. Prerequisites and related notes

Read [[SSID-and-BSSID]], [[Wireless-Association]], [[Wireless-Authentication]], [[WPA2-Personal]], [[WPA3-Personal]], [[Wireless-Reconnaissance]], and [[Rogue-Access-Points]] first. Understanding the four-way handshake of [[WPA2]] helps explain why a shared password does not prove the AP is genuine.

## 3. Frames and fields involved

An evil twin lives in the management-plane. The relevant frames and fields are:

| Frame (802.11 subtype) | Field used | Role in the evil twin |
|---|---|---|
| Beacon (type 0, subtype 8) | SSID IE, BSSID (`wlan.bssid`), RSN IE, channel | Announces the fake network |
| Probe Request (0,4) | `wlan.ssid` | Client asks "are you LabNet?" |
| Probe Response (0,5) | SSID IE, RSN IE, BSSID | Fake AP answers on behalf of the name |
| Authentication (0,11) | Authentication algorithm, status | Open-system or shared-key exchange |
| Association Request (0,0) | SSID, capabilities | Client requests to join the fake AP |
| Association Response (0,1) | Status code, AID | Fake AP accepts the client |
| EAPOL-Key (data) | Key descriptor, nonce, MIC | Four-way handshake proves the password |

The critical insight is in the Frame Control field: management frames have type bits `00`, their `Protected Frame` bit (bit 14) is normally 0, and they are not authenticated unless [[Protected-Management-Frames]] is active. A client therefore cannot tell, from a beacon alone, whether the AP is the real one. It can only see that the SSID matches. The BSSID differs, and the RSN Information Element (which advertises cipher and authentication suites) may differ — those differences are the basis of detection.

| Beacon element on real AP | Beacon element on evil twin | What a WIDS looks for |
|---|---|---|
| SSID `LabNet` | SSID `LabNet` (identical) | Same name, two BSSIDs |
| BSSID in inventory | Unknown BSSID | New hardware address |
| RSN: WPA3-Enterprise | RSN: WPA2-Personal or open | Security downgrade |
| Channel 6 | Channel 1 or 11 | Unexpected channel |
| Signal -50 dBm near AP | Signal -35 dBm | Implausibly strong signal |

## 4. Attack mechanism, normal versus abnormal behaviour

Normal behaviour: one BSSID advertises `LabNet` on channel 6 with a fixed RSN IE; clients associate with that BSSID. Abnormal behaviour: a second BSSID advertises the same `LabNet`, often on a different channel, with a different RSN IE or stronger signal; clients begin associating with the new BSSID.

Prerequisites for the attacker:

1. Knowledge of the target SSID and, if protected, its passphrase or an Enterprise configuration the client will accept.
2. A monitor/injection-capable adapter locked to a channel the client scans, or simultaneous APs on several channels.
3. For a seamless attack, a way to give the client Internet access (a second uplink or NAT through a lab network) so the client does not disconnect.

Root cause: the SSID is a name, not an identity. There is no standard mechanism in personal mode that lets a client verify the AP's identity before handing over authentication data and traffic.

```mermaid
sequenceDiagram
    participant R as Real AP (owned)
    participant C as Lab client (owned)
    participant E as Evil twin (attacker-owned AP)
    R->>C: Beacon SSID=LabNet, BSSID=AA, RSN=WPA3
    C->>R: (associated on channel 6)
    E->>C: Beacon SSID=LabNet, BSSID=BB, stronger signal, RSN=WPA2
    Note over C: Client sees familiar name and better signal
    C->>E: Probe Request SSID=LabNet
    E->>C: Probe Response SSID=LabNet, BSSID=BB
    C->>E: Authentication Request / Response
    C->>E: Association Request
    E->>C: Association Response (accept)
    C->>E: EAPOL message 1/4 .. 4/4 (shared password)
    E->>C: DHCP offer and IP configuration
    C->>E: HTTP request / DNS query
    E->>C: Captive portal page (lab page only)
    Note over R,C: WIDS sees duplicate SSID with different BSSID and RSN
```

The diagram shows two phases. First the attacker makes itself visible with a stronger beacon; the client's roaming logic then prefers it. Second, the attacker completes a normal association and handshake, because it knows the lab password. Only the duplicate-SSID correlation at the end exposes the attack. The RSA/EAPOL exchange is not broken cryptographically; the client is simply talking to the wrong party.

## 5. Security weakness

Personal-mode WPA2/WPA3 proves possession of a shared secret, but the secret is shared by every user and every AP. Nothing in the protocol says "this BSSID is the one the organisation owns". Enterprise mode with EAP ([[EAP]]) can authenticate the server using a certificate, but only if the client validates the certificate and its chain correctly — a misconfigured client that accepts any certificate is vulnerable too. [[OWE]] (Opportunistic Wireless Encryption) encrypts open networks but does not by itself prove AP identity. [[Protected-Management-Frames]] protects beacons and deauthentication frames from spoofing only when both sides support it and the AP's management key is managed.

## 6. Impact

- Confidentiality loss: DNS queries and unencrypted traffic are visible; HTTPS may still protect content, but captive portals can harvest typed credentials.
- Integrity loss: an attacker can inject or modify traffic in a [[Wireless-MITM|man-in-the-middle]] position.
- Downgrade: clients may fall back to weaker security, enabling further attacks such as [[Wireless-Password-Attacks]] offline analysis.
- Availability: clients may lose connectivity if the twin does not provide a working uplink.

## 7. Detection methods

Wireless IDS detection relies on seeing two beacons with the same SSID but different BSSIDs or contradictory RSN IEs. Kismet, running on a monitor-mode adapter, tracks BSSIDs and SSIDs as separate devices and can alert on duplicate SSIDs or new devices; thresholds are configured in Kismet's alert rules (see References).

Wireshark filters applied to a capture from your own lab:

```text
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.ssid == "LabNet"
wlan.bssid == 00:11:22:33:44:55
wlan.sa == 00:11:22:33:44:55
wlan.fc.type == 0 && wlan.fc.subtype == 1
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.da == aa:bb:cc:dd:ee:ff
eapol
```

Group the beacon filter by `wlan.bssid` and look for the same `wlan.ssid` under two addresses. Compare the RSN Information Element of each. The Association Response filter (subtype 1) shows status codes; many refusals from one AP can indicate a misconfigured twin. The `eapol` filter reveals handshake frames, whose number and timing can hint at forced re-associations. A deauthentication filter (subtype 12) combined with `wlan.da` shows whether your own clients are being pushed off the real AP toward the twin.

Monitor mode and channel selection matter here more than anywhere else: if you capture only channel 6 and the twin transmits on channel 1, you will see nothing. Use a sensor per channel or a hopping adapter, and accept that hopping may miss short beacon bursts. For an authoritative lab test, lock a second adapter to the twin's channel.

## 8. Prevention and mitigation

- Deploy [[WPA3-Enterprise]] with [[IEEE-802.1X]] and strict server-certificate validation on clients; this gives cryptographic proof of the network identity.
- Enable [[Protected-Management-Frames]] where supported, so forged deauthentication and certain management frames are rejected.
- Use [[WPA3-Personal]] with SAE instead of WPA2-Personal where possible; SAE resists offline dictionary attacks and improves the handshake (see [[WPA3]]).
- Run a WIDS ([[Wireless-Intrusion-Detection]]) that alerts on duplicate SSIDs and unknown BSSIDs, and maintain an AP inventory.
- Disable automatic connection to open or unknown networks on client devices; prefer networks in a managed profile.
- Segment guest traffic and use [[Wireless-Client-Isolation]] to limit the damage if a client attaches to a twin.

Mitigation after detection: verify the claim against the wired inventory, locate the transmitter by signal strength, disable the offending wired port, and push a configuration change to clients so they stop preferring the SSID. Do not attempt to disrupt a twin that is not yours.

## 9. Defensive detection and mitigation exercise

Objective: demonstrate that a duplicate SSID is detectable, then prove that strict certificate validation prevents automatic attachment.

1. Configure your production lab AP: SSID `LabNet`, channel 6, WPA2-Personal with dummy passphrase `Lab-Only-Password-123`. Note its BSSID and RSN IE from a beacon capture.
2. Configure a second AP you own with the same SSID `LabNet` on channel 11, using WPA2-Personal and a different BSSID. Set a higher transmit power so your own test client prefers it. This is the simulated evil twin; it connects only to your isolated lab network.
3. Start Kismet and let both APs run. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 8 && wlan.ssid == "LabNet"` and confirm two distinct `wlan.bssid` values, with different channels and RSN IEs.
4. Associate your own client and observe via `eapol` and `wlan.fc.type == 0 && wlan.fc.subtype == 0` that it completed a fresh handshake with the twin's BSSID.
5. Mitigate: reconfigure the twin to use WPA3-Enterprise with a RADIUS server and enable strict server-certificate checking on the client (see [[WPA2-Enterprise]] and [[RADIUS-Configuration]] in the Network-Defenses domain). Repeat and confirm the client refuses to attach to the WPA2-Personal twin.
6. Optionally enable [[Protected-Management-Frames]] on the real AP and verify that forged management frames from your lab tools are rejected.

Verification: you should be able to show a capture with one SSID and two BSSIDs, and a client configuration that now rejects the weaker twin. Cleanup: power down the twin, stop Kismet, delete `wlan0mon` with `sudo iw dev wlan0mon del`, and restore client settings.

## 10. Limitations and current practice

A twin running on multiple channels can be hard to characterise with a single sensor. A twin that perfectly clones the real BSSID (MAC address) and RSN IE is essentially indistinguishable by passive observation alone; in that case wired-side evidence and RF location become decisive. Modern clients randomise probe MAC addresses, which complicates tracking individual victims but not duplicate-SSID detection. Current best practice combines WPA3-Enterprise with validated certificates, management-frame protection, and continuous WIDS monitoring, as described in [[Wireless-Security-Auditing]].

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Adversary-in-the-Middle, Technique T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
