---
title: Wireless Denial of Service
aliases:
  - Wi-Fi DoS
  - Wireless Jamming
  - WLAN Availability Attacks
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

# Wireless Denial of Service

> [!info]+ Key idea
>
> Wireless denial-of-service attacks deny legitimate clients the use of a WLAN by consuming the shared radio medium, flooding management frames, or forcing repeated disconnections. Because Wi-Fi is a shared half-duplex medium, a single nearby transmitter can disrupt every device on the same channel.

> [!warning]+ Authorized use only — own AP, own clients, isolated lab
>
> Perform jamming or flood tests only in a shielded lab or with extremely short bursts against your own AP and clients, and obey local radio regulations. Never jam, flood, or deauthenticate third-party or public networks. Many jurisdictions prohibit deliberate interference with radio services; this note is for defensive understanding and controlled lab validation only.

## 1. What makes wireless DoS different

On a wired network, a switch isolates each port, so one host's flood mainly affects its own link until upstream links saturate. On a wireless network, all devices on a channel share one half-duplex medium: only one transmitter can send at a time, and every other station must defer. An attacker in range can therefore deny service without ever authenticating, simply by transmitting.

Wireless DoS falls into three families:

- Physical-layer jamming: transmitting a continuous signal on the channel so legitimate devices sense a busy medium and defer, or receive corrupted frames. This is a radio problem, not a protocol problem.
- Management-frame floods and teardowns: abusing unauthenticated management frames to disconnect clients or exhaust the AP (see [[Management-Frame-Attacks]], [[Deauthentication-Attacks]], and [[Disassociation-Attacks]]).
- Protocol-state exhaustion: forcing repeated associations or handshakes so the AP spends resources on authentication instead of data.

## 2. Prerequisites and related notes

Read [[IEEE-802.11-Architecture]], [[Wireless-Channels]], [[Wireless-Management-Frames]], [[Deauthentication-Attacks]], [[Disassociation-Attacks]], [[Management-Frame-Attacks]], and [[Protected-Management-Frames]] first. Concepts from [[DoS-Fundamentals]] in the Network-Attacks domain help frame the availability objective.

## 3. Frame types and fields involved

| Attack family | Frame or signal | 802.11 type/subtype | Field of interest |
|---|---|---|---|
| Jamming | Continuous radio energy | none (physical layer) | Channel, signal strength |
| Deauth flood | Deauthentication | 0 / 12 | `wlan.da`, `wlan.sa`, reason code |
| Disassoc flood | Disassociation | 0 / 10 | `wlan.da`, `wlan.sa`, reason code |
| Beacon flood | Beacon | 0 / 8 | SSID, BSSID |
| Auth flood | Authentication | 0 / 11 | `wlan.sa`, status |
| Assoc flood | Association Request | 0 / 0 | `wlan.sa`, capabilities |
| Probe flood | Probe Request | 0 / 4 | SSID, `wlan.sa` |

The Frame Control type and subtype bits identify each frame, and the source address `wlan.sa` is spoofable. A flood can target one client via `wlan.da` or all clients via the broadcast address `ff:ff:ff:ff:ff:ff`. The FCS is recomputed by the injecting adapter, so the frames appear valid at the link layer.

Normal behaviour: beacons at a steady interval, occasional management frames, data traffic that uses the medium cooperatively. Abnormal behaviour: frame rates orders of magnitude above baseline, a channel that appears busy to clients with no legitimate traffic, or many clients disconnecting simultaneously.

## 4. Attack mechanisms

Jamming works at the physical layer. A transmitter emits a signal on the target channel, raising the noise floor so that legitimate devices either sense the medium as busy and defer, or attempt to transmit and suffer Frame Check Sequence errors. Because 802.11 has no authentication at the physical layer, no protocol fix can stop a sufficiently strong jammer; mitigation is physical (locate and remove the source, shield the area, change channel).

A useful mental model is airtime occupancy. A 1500-octet frame sent at the legacy 1 Mbps rate occupies the medium for roughly 12 milliseconds, while the same frame at 54 Mbps occupies it for well under a millisecond. An attacker that forces low data rates, or that transmits a continuous carrier which triggers Clear Channel Assessment (the mechanism that makes a station defer when it senses energy on the channel), can consume most of a channel's capacity with modest hardware. A jammer therefore need not send valid 802.11 frames at all: random energy is enough to keep legitimate stations waiting. This is why a protocol fix such as PMF helps against forged teardown frames but cannot help against physical-layer interference.

Management-frame attacks work at the protocol layer. A deauthentication flood sends many forged teardown frames toward a client or broadcast address. A beacon flood creates thousands of fake networks, filling client scan results. An authentication or association flood consumes AP resources. These frames are small, so a modest adapter can generate high rates. [[Protected-Management-Frames]] blocks the teardown frames when required on both sides, but does not stop jamming or floods of other management subtypes.

```mermaid
flowchart TD
    A[Attacker within radio range] --> B[Physical layer: continuous noise on channel]
    A --> C[Management layer: forged subtype 12/10 floods]
    A --> D[Management layer: subtype 8/0/4/11 floods]
    B --> B1[Legitimate devices defer or corrupt frames]
    C --> C1[Clients repeatedly disconnect and reconnect]
    D --> D1[AP resources and scan lists exhausted]
    B1 --> E[Availability lost for all clients on channel]
    C1 --> E
    D1 --> E
```

The diagram shows three paths to the same outcome. Physical jamming and management floods are complementary: an attacker may use both. Detection must therefore cover both RF measurements and frame counts.

## 5. Security weakness and impact

Root cause for protocol attacks: unauthenticated management frames and the shared medium. Root cause for jamming: radio spectrum is open and 802.11 has no physical-layer authentication. Impact:

- Loss of availability for all clients on a channel or BSS.
- Repeated reconnections, which also generate handshakes that assist [[Wireless-Password-Attacks]].
- Battery drain on mobile clients from repeated scanning and reconnection.
- Business disruption and support load; safety implications if wireless is used for critical communications.
- A denial-of-service condition reported in some routers during WPS brute-force attempts (see [[WPS-Weaknesses]]).

Limitations: the attacker must be in radio range; a strong jammer is distinguishable by RF analysis; PMF defeats teardown-frame attacks; and changing channel can evade a narrowband jammer, though a determined attacker can follow.

## 6. Detection methods

RF-side indicators: a sustained high noise floor, low signal-to-noise ratio on the AP, and Frame Check Sequence errors reported by the adapter. A spectrum analyser or a wireless adapter reporting radiotap signal and noise values can reveal a jammer.

Frame-side indicators with Wireshark filters on your own capture:

```text
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.fc.type == 0 && wlan.fc.subtype == 10
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.fc.type == 0 && wlan.fc.subtype == 11
wlan.ssid == "LabNet"
wlan.sa == 00:11:22:33:44:55
```

Count each subtype over time and compare to a baseline captured from your own AP. A deauthentication rate far above the normal near-zero rate, or a beacon count that jumps by orders of magnitude, is a clear signal. Group by `wlan.sa` to find a single flooding source, and inspect `wlan.ssid` to confirm the affected network. [[Kismet]] can raise flood-style alerts for deauthentication, disassociation, beacons, probes, and authentication; tune thresholds using your baseline (see References).

Monitor mode is required because managed-mode adapters do not report all management frames. Channel selection is critical: place sensors on every channel in use, because a flood on one channel is invisible to a sensor on another. For jamming, channel selection also determines which RF environment you measure.

## 7. Prevention and mitigation

- Enable and require [[Protected-Management-Frames]] and use [[WPA3-Personal]] or [[WPA3-Enterprise]] to defeat teardown-frame attacks.
- Deploy WIDS with flood detection and alerting ([[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]]).
- Plan channels carefully to reduce overlap, and use 5 GHz or 6 GHz where possible; 6 GHz requires PMF.
- Reduce transmit power and use directional antennas to limit how far your signal — and therefore the attack surface — extends.
- Maintain a legal and physical response plan for jamming: locate the transmitter with direction finding, then involve the appropriate authority if it is not on your premises.
- Rate-limit management frames on the AP where the vendor supports it.
- Use wired fallback for critical services so a WLAN outage is not a total outage.

Mitigation during an incident: identify the affected channel, switch clients to a different channel or band if possible, enable PMF enforcement, and locate the source. Do not attempt to jam back.

## 8. Defensive detection and mitigation exercise

Objective: measure a baseline, generate controlled management-frame floods against your own AP, detect them, then enable PMF and verify improved resilience. Keep all transmissions short and within your lab.

1. Configure your lab AP: SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`. Associate your own client.
2. Capture a five-minute baseline on a monitor-mode adapter locked to channel 6. Record counts for subtypes 12, 10, 8, 4, and 11, plus average signal and noise from radiotap data.
3. From your own injection-capable adapter, generate a short deauthentication burst toward your client. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 12` and count the spike. Observe the client's reconnection behaviour.
4. Generate a short beacon flood with a few synthetic SSIDs and confirm the beacon count exceeds baseline using `wlan.fc.type == 0 && wlan.fc.subtype == 8`. Note whether Kismet raises a flood alert.
5. Detection: produce a table comparing baseline and attack counts for at least three subtypes, with the display filter used for each. This table is your detection rule specification.
6. Mitigate: set the AP and client to WPA3-Personal (PMF required). Repeat step 3 and confirm the client remains connected despite the forged frames still appearing in the capture. Repeat step 4 and confirm your WIDS still detects the beacon flood.
7. Document residual risk: jamming is not solved by PMF and would still require RF location and physical response.

Verification: baseline versus attack count table, a post-PMF capture, and a written note on the jamming limitation. Cleanup: stop injection and capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, restore AP settings, and remove synthetic SSIDs.

## 9. Limitations and current practice

A lab adapter is not a high-power jammer, and deliberate jamming may be illegal; the exercise therefore focuses on management-frame floods, which are safe to demonstrate briefly on your own equipment. PMF reduces protocol-based DoS but not physical interference. Modern Wi-Fi continues to add protections — 6 GHz requires PMF, and WPA3 is widely available — but legacy devices keep older attack surfaces alive. The practical defence is layered: strong authentication, protected management frames, RF monitoring, careful channel planning, and an incident response process.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Network Denial of Service, Technique T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
