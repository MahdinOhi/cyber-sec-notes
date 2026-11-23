---
title: Wireless Man-in-the-Middle
aliases:
  - Wireless MITM
  - Wi-Fi Man-in-the-Middle
  - Wireless Relay Attack
tags:
  - network-security
  - wireless-security
  - adversary-in-the-middle
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Man-in-the-Middle

> [!info]+ Key idea
>
> A wireless man-in-the-middle (MITM) places the attacker between a client and the network so that traffic passes through the attacker's device. Because 802.11 management frames are unauthenticated and clients may join a fake AP automatically, an attacker within radio range can relay, observe, delay, or modify communications.

> [!warning]+ Authorized use only — own AP, own clients, isolated lab
>
> Build MITM setups only between devices and access points you own, on an isolated lab network. Never intercept, redirect, or modify traffic belonging to third parties or public networks. Never use deauthentication against clients you do not own. See also [[Evil-Twin-Attacks]] and [[KRACK-Fundamentals]] for the techniques this note builds on.

## 1. What a wireless MITM is

In a man-in-the-middle attack, an adversary secretly relays or intercepts communication between two parties that believe they are talking directly to each other. On a wired network this might be achieved with [[ARP]] spoofing. On a wireless network there are several additional routes:

- Evil twin with uplink: the attacker runs a fake AP with a trusted SSID and forwards traffic to the real network through a second adapter or a wired connection, so the victim keeps working while all traffic is visible.
- Rogue AP bridging: an unauthorised AP is plugged into the lab network and acts as a transparent bridge (see [[Rogue-Access-Points]]).
- Channel-based MITM: the attacker uses radio manipulation so the victim communicates through the attacker's channel while the real AP is also reachable; the KRACK researchers described this position and noted that it permits delaying, blocking, and replaying frames (see [[KRACK-Fundamentals]]).
- Layer-2 spoofing on a shared WLAN: ARP poisoning between clients on the same BSS, similar to the wired technique.

The goal is usually to read traffic, modify it, harvest credentials, or prepare a further attack. [[Wireless-Eavesdropping]] is passive; MITM is active because the attacker inserts itself into the path.

## 2. Prerequisites and related notes

Read [[IEEE-802.11-Architecture]], [[Evil-Twin-Attacks]], [[Rogue-Access-Points]], [[Wireless-Eavesdropping]], [[Deauthentication-Attacks]], [[KRACK-Fundamentals]], and [[ARP-Spoofing]] from the Network-Attacks domain first. Understanding the four-way handshake of [[WPA2]] and the role of certificates in [[WPA2-Enterprise]] is important for the prevention section.

## 3. Frames and fields involved

| Layer | Frame or protocol | Field of interest | MITM relevance |
|---|---|---|---|
| 802.11 management | Beacon (0,8) | SSID, BSSID, channel | Fake AP impersonates the network |
| 802.11 management | Deauthentication (0,12) | `wlan.sa`, `wlan.da`, reason | Forces victim to reconnect |
| 802.11 management | Association (0,0/1) | BSSID, status | Victim joins attacker's BSS |
| 802.11 data | EAPOL-Key | Nonces, MIC | Handshake with attacker's AP |
| Layer 3 | ARP | Sender MAC/IP, target MAC/IP | Poisoned mappings redirect traffic |
| Layer 3 | DHCP | Gateway, DNS options | Attacker becomes default gateway |
| Layer 7 | DNS / HTTP | Query name, Host header | Redirects and credential capture |

The 802.11 frame control fields are ordinary: management frames have type bits `00`, data frames `10`. Nothing in a Beacon or Association Response proves the AP is the legitimate one in a personal-mode network. That is the enabling weakness. On a PMF-protected network, forged deauthentication frames are rejected, but an evil twin with the correct passphrase can still associate clients; only server-certificate validation in enterprise mode reliably prevents that.

Normal behaviour: a client associates with one BSSID, one default gateway answers ARP requests, and traffic flows client-to-AP-to-network. Abnormal behaviour: the client's traffic takes a path through an unexpected MAC address, ARP replies map the gateway to a client's MAC, or the client's BSSID changes while the SSID stays the same.

## 4. Attack mechanism

An evil-twin-based MITM works as follows. The attacker configures a fake AP with the target SSID, enables NAT and forwarding so the victim can reach the Internet or lab services, and uses a stronger signal (or a forced deauthentication in the lab) to attract the client. The client completes a normal association and handshake with the attacker, because the attacker knows the lab passphrase. All subsequent traffic crosses the attacker's bridge, where it can be observed or altered.

```mermaid
sequenceDiagram
    participant C as Lab client (owned)
    participant R as Real lab AP (owned)
    participant E as Attacker AP (owned, lab only)
    participant S as Lab server (owned)
    R->>C: Beacon SSID=LabNet, BSSID=AA
    E->>C: Beacon SSID=LabNet, BSSID=BB, stronger signal
    C->>E: Probe / Authentication / Association
    E->>C: Association Response (accept)
    C->>E: EAPOL handshake (known lab passphrase)
    E->>R: Separate adapter associated as a client (uplink)
    C->>E: DNS query / HTTP request
    E->>S: Forwarded request (attacker can read or modify)
    S->>E: Response
    E->>C: Forwarded response
    Note over C,E: WIDS sees duplicate SSID, two BSSIDs, ARP changes
```

The diagram shows why this attack is powerful: the attacker maintains two simultaneous associations — one as an AP toward the victim, one as a client toward the real AP. The forwarding path (middle arrows) gives the attacker full visibility. The final note identifies the detectable evidence: a duplicate SSID with two BSSIDs and changes in ARP mappings. If the attacker instead poisons ARP on a shared BSS, the wireless frames are unchanged and only the ARP tables reveal the attack, which is why wired-style ARP Inspection concepts also apply.

Prerequisites: radio proximity, monitor/injection or AP capability, an uplink, knowledge of the SSID and passphrase for a protected network, and correct channel configuration. Root cause: no cryptographic binding between the SSID and a specific authorised AP in personal mode, plus unauthenticated management frames.

## 5. Security weakness and impact

- SSID is a name, not an identity, so clients can be fooled into associating with the wrong AP.
- Management frames are unauthenticated without [[Protected-Management-Frames]].
- Shared passphrases mean anyone who knows the password can impersonate the AP.
- Many clients auto-join remembered networks and may ignore certificate warnings on portals.

Impact: confidentiality loss (traffic observation), integrity loss (content modification, injection), credential theft (fake portals, [[Captive-Portal-Abuse]]), and enablement of deeper attacks such as TLS downgrading or KRACK setup. [[Wireless-Eavesdropping]] becomes far more effective once the attacker controls the path.

Limitations: the attacker needs proximity and an uplink; encrypted protocols with validated certificates still protect content; and enterprise authentication with proper certificate checking defeats fake APs. A poorly configured MITM can also break connectivity, drawing attention. Because the attacker's device forwards packets, your own clients' traffic may show changed IP TTL values, additional latency, and a different TCP/IP fingerprint; these side effects are useful detection signals in a lab capture. A MITM that uses ARP poisoning on a shared BSS instead of a fake AP leaves the 802.11 frames unchanged, so wired-style ARP monitoring is required in that case.

## 6. Detection methods

Wireless-side detection uses a WIDS such as [[Kismet]]: look for duplicate SSIDs with different BSSIDs, unexpected BSSIDs, and management-frame anomalies. See [[Evil-Twin-Attacks]] and [[Wireless-Intrusion-Detection]].

Wired-side and host-side detection:

- Compare the ARP cache on your own lab client before and after (`ip neigh` on Linux, `arp -a` on Windows). If the gateway's IP maps to a client MAC, that is ARP poisoning.
- Inspect DHCP lease tables for duplicate client identifiers or a rogue gateway address.
- On switches, look for one port with many MAC addresses, which suggests a NATting bridge.

Wireshark filters on your own capture:

```text
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.ssid == "LabNet"
wlan.bssid == 00:11:22:33:44:55
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
arp
eapol
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

Group beacons by `wlan.ssid` and `wlan.bssid` to find duplicate names. The `wlan.sa` and `wlan.da` filters trace claimed senders and receivers. The `arp` filter reveals poisoned mappings; `eapol` shows whether a fresh handshake with an unexpected BSSID occurred. The deauthentication filter (subtype 12) supplies that spike: correlate a BSSID change with an ARP change and a deauthentication increase for high-confidence detection.

Monitor mode and channel selection remain essential: a managed client cannot report other devices' beacons, and a sensor on the wrong channel cannot see the fake AP. Two sensors locked to different channels provide better coverage than a hopping one for short events.

## 7. Prevention and mitigation

- Deploy [[WPA3-Enterprise]] or [[WPA2-Enterprise]] with [[IEEE-802.1X]] and strict server-certificate validation; this gives the client proof of the network's identity.
- Enable [[Protected-Management-Frames]] to block forged deauthentication that supports client steering.
- Use [[Wireless-Client-Isolation]] and [[Guest-Network-Isolation]] so even an attached attacker cannot reach other clients.
- Enable Dynamic ARP Inspection and DHCP snooping on wired infrastructure where available, and validate gateway ARP mappings on hosts.
- Run continuous WIDS monitoring ([[Wireless-Monitoring]], [[Rogue-AP-Detection]]).
- Require TLS with validated certificates and consider a VPN for sensitive traffic, as defence in depth.
- Maintain an AP inventory so unexpected BSSIDs stand out.

Mitigation after detection: remove the rogue device if it is on your premises, disable its wired port, rotate credentials typed during the incident, clear poisoned ARP caches on affected lab hosts, and push client configuration changes so they stop trusting the fake SSID.

## 8. Defensive detection and mitigation exercise

Objective: build a lab MITM between your own devices, detect it, then apply controls that prevent it.

1. Configure the real lab AP: SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`, connected to a lab server segment. Associate your victim client and note its BSSID and gateway ARP mapping.
2. Configure a second AP you own with the same SSID on channel 11 and a higher transmit power, with NAT forwarding to the same isolated lab network so the victim retains connectivity. This is the attacker AP; all devices are yours.
3. Capture on a monitor-mode adapter locked to channel 6, then on channel 11. Use `wlan.fc.type == 0 && wlan.fc.subtype == 8 && wlan.ssid == "LabNet"` to show two BSSIDs for one name.
4. Observe the victim client re-associate with the attacker's BSSID and complete a fresh `eapol` handshake. Check `ip neigh` on the victim and record any gateway address change.
5. Detection: generate a short alert report combining the duplicate-SSID evidence, the BSSID change, and the ARP change. If Kismet is running, note any new-device or duplicate-SSID alert.
6. Mitigate: reconfigure the network to WPA3-Enterprise with a RADIUS server and strict certificate validation on the client, enable PMF and client isolation, and enable ARP inspection on the wired lab switch. Repeat the test and confirm the client refuses to join the fake AP and that ARP spoofing is blocked.
7. Remove the attacker AP and document the results.

Verification: captures showing the duplicate BSSIDs, a host ARP log, and a post-mitigation capture where the client stays with the legitimate AP. Cleanup: power down the second AP, stop capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore client configuration.

## 9. Limitations and current practice

An MITM with a working uplink can be invisible to the victim, which is why detection must be network-side. Enterprise authentication with validated certificates is the decisive control; portals and shared passwords are not. Modern client operating systems warn about duplicate networks and certificate errors but do not always prevent association. Current guidance combines WPA3-Enterprise, PMF, wired NAC, ARP inspection, and WIDS monitoring as layered defence.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Adversary-in-the-Middle, Technique T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2](https://doi.org/10.1145/3133956.3134027) — Mathy Vanhoef and Frank Piessens, ACM CCS, 2017. Accessed 2026-11-23.
