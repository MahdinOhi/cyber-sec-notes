---
title: Management Frame Attacks
aliases:
  - 802.11 Management Frame Spoofing
  - Wireless Control Plane Attacks
  - Management Frame Injection
tags:
  - network-security
  - wireless-security
  - spoofing
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Management Frame Attacks

> [!info]+ Key idea
>
> Management frame attacks forge or flood the 802.11 frames that create, maintain, and tear down wireless links. Because baseline 802.11 management frames are unauthenticated, an attacker with monitor and injection capability can impersonate an AP or client, disconnect users, flood the air with fake networks, or manipulate channel and action frames.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Inject management frames only toward access points and clients you own, in an isolated lab, or study prepared captures. Never flood nearby networks, never spoof third-party APs or clients, and never deauthenticate devices you do not own. [[Deauthentication-Attacks]] and [[Disassociation-Attacks]] are the specific teardown frames described in their own notes.

## 1. What management frames do

IEEE 802.11 defines three main frame types: management (type 0), control (type 1), and data (type 2). Management frames establish and terminate connections and advertise network capabilities. Control frames (RTS, CTS, ACK) help deliver data reliably. Data frames carry upper-layer traffic. Management frames are the "control plane" of Wi-Fi, and they are the target of this class of attacks.

The important management subtypes are:

| Subtype | Frame | Normal purpose | Abuse |
|---|---|---|---|
| 0 | Association Request | Client asks to join a BSS | Flood to exhaust AP resources |
| 1 | Association Response | AP accepts or refuses | Forged rejection to deny a client |
| 2 | Reassociation Request | Client moves between APs | Forge to trigger handshakes |
| 3 | Reassociation Response | AP reply | Spoof in roaming attacks |
| 4 | Probe Request | Client asks which APs exist | Flood to exhaust or scan |
| 5 | Probe Response | AP answers | Forged responses from a fake AP |
| 8 | Beacon | AP announces itself | Beacon flood with thousands of fake SSIDs |
| 10 | Disassociation | Ends association | Disconnect clients (see [[Disassociation-Attacks]]) |
| 11 | Authentication | Begins authentication | Authentication flood |
| 12 | Deauthentication | Ends authentication | Disconnect clients (see [[Deauthentication-Attacks]]) |
| 13 | Action | Requests changes such as channel switch | Force clients to another channel |

The enabling weakness is that none of these frames has a cryptographic integrity check in baseline 802.11. A receiver checks the MAC header and, if the frame looks plausible, acts on it. [[Protected-Management-Frames]] (IEEE 802.11w) added integrity protection for a subset — deauthentication, disassociation, and action frames — and is required in WPA3. Unicast protected management frames carry a message integrity code derived from the pairwise key; broadcast and multicast ones use a broadcast/multicast integrity protocol with an integrity group key. Beacons, probe requests, and probe responses are not protected, so PMF does not stop beacon floods or SSID impersonation. That boundary matters when you write detection rules: a PMF-enabled network should alert on any unprotected teardown frame, but it still needs inventory-based monitoring to catch fake beacons.

## 2. Prerequisites and related notes

Read [[Wireless-Management-Frames]], [[IEEE-802.11-Architecture]], [[Wireless-Reconnaissance]], [[Deauthentication-Attacks]], [[Disassociation-Attacks]], [[Protected-Management-Frames]], and [[Wireless-Denial-of-Service]] first.

## 3. Frame structure common to management frames

All management frames share a header layout:

| Field | Size | Relevance to attacks |
|---|---|---|
| Frame Control type/subtype | 2 + 4 bits | Selects the exact attack frame |
| To DS / From DS | 1 bit each | Usually 0 for management |
| Address 1 (`wlan.da`) | 6 octets | Receiver or broadcast |
| Address 2 (`wlan.sa`) | 6 octets | Claimed source — the field attackers spoof |
| Address 3 (`wlan.bssid`) | 6 octets | BSS context |
| Sequence Control | 2 octets | Can be manipulated to evade naive filters |
| Frame body | variable | Reason code, SSID, capabilities, IEs |
| FCS | 4 octets | Recomputed by the injecting adapter |

For spoofing to work, the attacker sets `wlan.sa` to the AP's BSSID (when impersonating the AP) or to a client's MAC (when impersonating a client), and sets `wlan.da` to the victim. The length of a management frame is small, which makes high-rate flooding easy for a lab adapter.

## 4. Normal versus abnormal behaviour

Normal: a mix of beacons at steady intervals, occasional probes, one authentication and association per joining client, and rare deauthentication/disassociation events. Abnormal:

- beacon or probe response rates far above normal, often with random SSIDs or BSSIDs;
- hundreds of authentication or association requests from one source in seconds;
- deauthentication or disassociation bursts against one client or broadcast;
- action frames announcing channel switches that do not match the AP's configured plan;
- management frames whose claimed `wlan.sa` does not match the RF location of the genuine device.

Rate, correlation, and signal strength are the three detection dimensions. A single frame is never enough.

## 5. Attack categories and mechanisms

```mermaid
flowchart TD
    A["Management frame injection (monitor + injection, correct channel)"] --> B["Teardown frames: subtype 10/12"]
    A --> C["Flood frames: subtype 0/4/8/11"]
    A --> D["Impersonation frames: subtype 5/1, beacon with cloned SSID"]
    A --> E["Action frames: subtype 13, channel switch announcements"]
    B --> B1["Disconnect a client or all clients"]
    C --> C1["Exhaust AP resources or hide real networks"]
    D --> D1["Steer clients to evil twin or false AP"]
    E --> E1["Move clients to another channel"]
```

Teardown frames are covered in the deauthentication and disassociation notes. Flood attacks include beacon floods (thousands of fake SSIDs that can fill client scan lists and confuse users), probe floods, and authentication/association floods that consume AP state. Impersonation includes forged Probe Responses and Association Responses from an evil twin. Action frames can request a channel switch, pushing clients away from the AP's channel toward an attacker-controlled one — the KRACK research noted the use of Channel Switch Announcements to manipulate clients.

Prerequisites for all categories: radio proximity, monitor mode with injection support, the exact channel of the target BSS, and knowledge of MAC addresses from reconnaissance. Root cause: the absence of authenticity and replay protection on management frames in baseline 802.11.

## 6. Security weakness and impact

Root cause: management frames are trusted without cryptographic proof of origin. Even when a network uses WPA2 encryption for data, management frames remain cleartext and forgeable. PMF fixes a subset when both sides support and require it; frames not covered by PMF can still be spoofed.

Impact varies by frame type:

- Teardown: loss of connectivity, repeated handshakes that aid password attacks.
- Floods: denial of service, degraded performance, difficulty finding the real network.
- Impersonation: client steering to evil twins, credential capture via fake portals (see [[Captive-Portal-Abuse]]).
- Action frames: channel disruption and setup for further attacks.

## 7. Detection methods

Kismet can raise flood-style alerts for beacons, probes, authentication, and deauthentication when counts exceed configured thresholds; alert names and thresholds vary by version, so check the Kismet documentation for your installation. Kismet also inventories BSSIDs and SSIDs, making duplicate-SSID and unknown-BSSID detection straightforward.

Wireshark filters applied to your own capture:

```text
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.fc.type == 0 && wlan.fc.subtype == 4
wlan.fc.type == 0 && wlan.fc.subtype == 11
wlan.ssid == "LabNet"
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
```

`wlan.fc.type == 0` selects all management frames; the subtype filters isolate deauthentication, beacons, probes, and authentication. `wlan.ssid`, `wlan.sa`, and `wlan.da` scope the analysis to your lab SSID and devices. Detection engineering should count frames per subtype over sliding windows and compare against a baseline captured from your own AP. Correlate with signal strength: a frame claiming to come from your AP but received at a very different power level is likely spoofed.

Monitor mode is mandatory: managed-mode adapters do not expose all management frames to software. Channel selection is equally important — put sensors on every channel your WLAN uses, because a flood on channel 11 is invisible to a sensor locked to channel 6. A hopping sensor samples channels and may undercount bursts.

## 8. Prevention and mitigation

- Enable and require [[Protected-Management-Frames]] on AP and clients; use [[WPA3-Personal]] or [[WPA3-Enterprise]] where possible.
- Deploy WIDS monitoring ([[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]]) with flood thresholds derived from your baseline.
- Maintain an AP inventory of expected BSSIDs, channels, and SSIDs.
- Use enterprise authentication with validated server certificates so fake APs cannot harvest credentials.
- Reduce RF footprint and use client isolation and segmentation to limit blast radius.
- Keep client drivers and AP firmware updated.

Mitigation when an attack is observed: locate the transmitter using multiple sensors, remove it if it is on your premises, switch clients to a PMF-enforced SSID, and clear any poisoned state on affected clients. Do not attempt to jam equipment outside your control.

## 9. Defensive detection and mitigation exercise

Objective: generate representative management-frame anomalies against your own AP and detect each with Wireshark and Kismet.

1. Configure your lab AP: SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`. Capture a five-minute baseline on a monitor-mode adapter locked to channel 6 and record normal counts for subtypes 8 (beacon), 4 (probe), 11 (authentication), and 12 (deauthentication).
2. Using your own injection-capable adapter on the same channel, generate a modest beacon flood with a few synthetic SSIDs. Apply `wlan.fc.type == 0 && wlan.fc.subtype == 8` and confirm the beacon count rises above baseline. Observe whether Kismet raises a beacon-related alert.
3. Generate a small authentication flood from your own adapter toward the lab AP. Apply `wlan.fc.type == 0 && wlan.fc.subtype == 11`; record the count and any AP log entries.
4. Send a short deauthentication burst to your own client and confirm the spike using `wlan.fc.type == 0 && wlan.fc.subtype == 12` plus `wlan.sa` and `wlan.da` filters.
5. Detection: write a short report that lists each anomaly, the subtype filter used, the count, and the baseline it exceeded. This is the core defensive skill of management-frame monitoring.
6. Mitigate: reconfigure the AP and client to require PMF (WPA3-Personal or 802.11w required). Repeat step 4 and confirm that the deauthentication frames are still visible to the sniffer but no longer disconnect the client. Repeat the beacon flood and confirm your WIDS alert threshold still catches it.
7. Document the results and remove all synthetic SSIDs.

Verification: baseline and anomaly counts for at least three subtypes, plus a post-PMF capture. Cleanup: stop injection and capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore AP settings.

## 10. Limitations and current practice

Flood detection depends on good baselines; a busy legitimate network can mimic an attack, so thresholds must be tuned per environment. PMF protects only a subset of management frames and only when both sides negotiate it; legacy clients can keep a network in mixed mode. Randomised client MAC addresses complicate per-device tracking. Modern 6 GHz operation requires PMF, which reduces the attack surface over time, but legacy 2.4 GHz and 5 GHz networks remain exposed. Continuous WIDS monitoring with tuned thresholds is the current practice.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Network Denial of Service, Technique T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
