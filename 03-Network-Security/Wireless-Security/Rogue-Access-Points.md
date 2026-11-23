---
title: Rogue Access Points
aliases:
  - Rogue AP
  - Unauthorized Wireless AP
  - Wireless Backdoor
tags:
  - network-security
  - wireless-security
  - access-control
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rogue Access Points

> [!info]+ Key idea
>
> A rogue access point is an AP that has been placed on a network without the administrator's permission. It creates an unmanaged radio entry point that can bypass the organisation's firewall, authentication, and monitoring, giving an attacker a hidden path into the wired network.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> All practical work in this note uses an access point you own, connected to a lab network you control, or a prepared capture. Never connect a rogue device to a network you do not own. Never scan, probe, or deauthenticate nearby or third-party wireless clients. See also [[Unauthorized-Access-Points]] for the asset-inventory view of the same problem.

## 1. Definition and why rogue APs matter

A rogue AP (a wireless access point installed without authorisation) is one of the oldest and most persistent WLAN threats. It differs from an [[Evil-Twin-Attacks|evil twin]] in intent and placement. An evil twin impersonates an existing SSID to attract clients; a rogue AP may simply exist as an extra, unapproved radio, sometimes with its own innocent-sounding name, and is often physically plugged into an Ethernet wall jack. The two overlap: an evil twin is a rogue AP when it is unauthorised, and a rogue AP becomes an evil twin when it clones a trusted name.

Rogue APs matter because they defeat the network boundary. A carefully designed firewall and [[IEEE-802.1X]] deployment mean nothing if someone plugs a small consumer router into a live wall port and gives it a weak password or no password at all. Traffic from that AP enters the internal network behind the firewall, and wireless clients that connect to it are outside the organisation's monitoring. NIST SP 800-153 identifies unauthorised APs as a central WLAN risk and recommends both technical controls and periodic scans (see References).

Common sources are well-meaning employees who want better Wi-Fi coverage, contractors, and attackers who gain physical access. Wireless bridging devices and "range extenders" can also create an unauthorised radio path without an obviously rogue-looking box.

## 2. Prerequisites and related notes

Read [[Wireless-Access-Points]], [[SSID-and-BSSID]], [[Wireless-Management-Frames]], [[Wireless-Reconnaissance]], [[Rogue-AP-Detection]], and [[Wireless-Security-Auditing]] first. The wired-side detection ideas rely on [[ARP]] and on switch/802.1X concepts.

## 3. How an AP announces itself — the evidence a rogue leaves

A rogue AP must transmit like any AP, and that is its weakness. Its Beacon frames reveal identity information in the clear.

| Beacon field or element | Normal AP behaviour | Rogue AP indicator |
|---|---|---|
| BSSID (`wlan.bssid`) | Matches the organisation's assigned OUIs and naming plan | Hardware address from an unknown vendor or not in the AP inventory |
| SSID (`wlan.ssid`) | Approved name, for example `CorpNet` | Unknown name, or a deliberate clone of an approved name |
| RSN Information Element | Matches the deployed WPA2/WPA3 policy | Weaker cipher, WPA-only, or open (no security) |
| Channel | Matches the planned channel plan | Unexpected channel, overlapping neighbouring channels |
| Signal strength | Consistent with an AP in a known location | Unexpectedly strong signal from an odd location |
| Beacon interval | Stable, typical ~102 ms | Erratic or unusual values |

The Frame Control field of these beacons is identical in structure to any management frame: type bits `00` (management), subtype bits `1000` (8, Beacon). The source address `wlan.sa` of a beacon equals the BSSID. The `Protected Frame` bit (bit 14) is not set on a beacon, so management frames remain readable even on a protected network. [[Protected-Management-Frames]] changes that for a subset of management frames but does not make the AP's existence secret.

If the rogue AP is plugged into the wired LAN, additional evidence appears at Layer 2 and Layer 3:

- Its wired interface sends ARP requests and replies from an unfamiliar MAC address and IP address.
- DHCP logs show a new lease for an unknown hardware address.
- Switch port counters show a new device (often with multiple MAC addresses behind one port if the rogue is a small router performing NAT).
- LLDP or CDP (Link Layer Discovery Protocol / Cisco Discovery Protocol, neighbour-discovery protocols that announce device identity) advertisements from the rogue, or the absence of them, break the expected topology.

## 4. Attack mechanism and prerequisites

For a rogue AP to be useful to an attacker, three conditions must hold:

1. Physical or logical access: the attacker can place a device with a radio and a wired connection (or is a legitimate user with a personal device).
2. Connectivity: the wired side reaches a useful network segment, often a user VLAN with access to internal services.
3. Attraction: clients must be willing to connect. A strong signal, no authentication, or a familiar SSID increases success. When the SSID is cloned, the attack becomes the evil twin described in [[Evil-Twin-Attacks]].

Root cause: the physical and link layers are often trusted implicitly. An Ethernet jack is assumed to lead only to an approved device, and wireless clients are assumed to attach only to approved APs. Neither assumption is enforced by 802.11 itself.

The attack flow is shown below. Note that no deauthentication is required if the goal is simply to create a separate open entry point; deauthentication is used only when the attacker wants to move existing clients, which is a separate technique covered in [[Deauthentication-Attacks]].

```mermaid
sequenceDiagram
    participant A as Attacker device
    participant R as Rogue AP (attacker-controlled)
    participant L as Lab wired switch
    participant C as Lab client (owned)
    A->>R: Configure SSID, channel, DHCP/NAT
    R->>L: Plug wired interface into lab port
    R->>C: Beacon (open or weak security)
    C->>R: Probe Request / Association Request
    R->>C: Association Response (accept)
    C->>R: DHCP Discover (lab range)
    R->>C: DHCP Offer / IP configuration
    C->>R: Encrypted or plaintext user traffic
    R->>L: Forward traffic onto wired lab segment
    Note over L,C: WIDS and switch logs reveal unknown BSSID + new MAC
```

The important part of the diagram is the final forwarding step: the rogue bridges two security domains. Everything before it resembles a normal AP association, which is why inventory-based detection works better than single-frame inspection.

## 5. Normal versus abnormal behaviour

On a controlled lab network, normal behaviour is a fixed set of BSSIDs on fixed channels with fixed security settings. Abnormal behaviour is any of:

- a new BSSID that is not in the approved inventory;
- an approved SSID advertised from an unexpected BSSID or channel (clone);
- a sudden increase in the number of APs heard;
- an AP whose signal strength suggests it is physically inside the building in an unapproved spot;
- a wired port that suddenly shows a new MAC address and NAT behaviour.

A single abnormal frame is not proof. Kismet and a WIDS correlate many frames over time. For example, Kismet tracks each BSSID as a device with a signal history and can be configured with alerts for new or unauthorised devices; the exact alert names and thresholds depend on the Kismet version, so consult the Kismet documentation in References.

## 6. Security weakness

802.11 provides no cryptographic proof that an AP is authorised. Beacons are unauthenticated unless [[Protected-Management-Frames]] with a properly managed integrity key is in use, and even then the AP must already be trusted. Enterprise authentication with [[IEEE-802.1X]] authenticates the client to the network, but consumer-style APs commonly rely on a shared password ([[WPA2-Personal]]), which does not identify the AP as an organisation-owned asset. The weakness is therefore administrative: no binding exists between a radio identity (BSSID) and an authorised physical device.

## 7. Impact

- Bypass of perimeter controls: traffic enters behind the firewall.
- Credential capture: if clients attach to an unencrypted or weakly protected rogue, an attacker can observe or intercept their traffic (see [[Wireless-Eavesdropping]] and [[Wireless-MITM]]).
- Persistent access: a plugged-in rogue can survive reboots of other equipment and remain unnoticed for months.
- Availability: a rogue on an overlapping channel can degrade the legitimate WLAN (see [[Wireless-Denial-of-Service]]).
- Compliance failure: unapproved radios break most WLAN security standards.

## 8. Detection methods

Wireless-side detection uses a monitor-mode adapter and a WIDS such as Kismet:

```bash
# Monitor mode, locked to the lab channel
sudo ip link set wlan0 down
sudo iw dev wlan0 interface add wlan0mon type monitor
sudo ip link set wlan0mon up
sudo iw dev wlan0mon set channel 6
kismet -c wlan0mon
```

Wireshark filters applied to your own capture:

```text
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.ssid == "LabNet"
wlan.bssid == 00:11:22:33:44:55
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
wlan.fc.type == 0 && wlan.fc.subtype == 4
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

The first filter lists every beacon, hence every AP you can hear. Compare `wlan.bssid` values against your inventory. The SSID filter groups beacons by name; if the same name appears with two different BSSIDs, investigate. The probe-request filter shows which SSIDs clients are asking for; a probe for an SSID you do not run may indicate a client previously attached to a rogue. The deauthentication filter (subtype 12) and the `wlan.da` filter help identify a rogue that is actively disconnecting your own clients; in a healthy lab the deauthentication count should be near zero.

Wired-side detection is equally important:

- Compare DHCP lease tables and ARP caches (`ip neigh` on Linux, `arp -a` on Windows) with the authorised AP list.
- Check switch MAC address tables for ports with multiple addresses (a NATting router exposes several wireless clients behind one wired MAC).
- Use 802.1X on wired ports so an unknown device cannot obtain network access at all; see [[802.1X-Deployment]] and [[NAC-Implementation]] in the Network-Defenses domain.

> [!tip]+ Correlation is the defence
>
> A rogue AP is confirmed when the wireless evidence (unknown BSSID) and the wired evidence (unknown MAC on a switch port) point to the same physical device. Either signal alone is noisy; together they are strong.

## 9. Prevention and mitigation

Preventive controls, ordered from strongest to weakest:

1. Wired 802.1X and network access control so unknown devices cannot join any switch port.
2. Physical port security, locked cabinets, and periodic walks to find unfamiliar hardware.
3. An approved AP inventory with expected BSSID, SSID, channel, and OUI (the first three octets of a MAC, which identify the manufacturer).
4. A wireless IDS with Kismet or a commercial WIDS that alerts on new BSSIDs and clone SSIDs.
5. Wireless client isolation and segmentation so even a successfully attached client reaches little (see [[Wireless-Network-Segmentation]]).
6. [[Protected-Management-Frames]] and [[WPA3-Enterprise]] where the client fleet supports them, reducing the value of a clone.

Mitigation once a rogue is found: disable the switch port, identify and remove the device, rotate any credentials that may have been exposed, and review DHCP and ARP logs to see which clients attached. Do not deauthenticate its clients unless those clients are yours and you have authorisation — otherwise you risk disrupting third parties.

## 10. Defensive detection and mitigation exercise

Objective: deploy your own "unauthorised" AP inside the lab and detect it with both wireless and wired evidence.

1. Configure your production lab AP: SSID `LabNet`, channel 6, WPA2-Personal, dummy passphrase `Lab-Only-Password-123`, connected to a lab switch port.
2. Record a baseline: the AP's BSSID, OUI, channel, and RSN settings using Kismet and `wlan.fc.type == 0 && wlan.fc.subtype == 8` in Wireshark.
3. Connect a second AP you own to a different lab port with SSID `LabNet-Guest` on the same channel. This is your simulated rogue. Do not use a network you do not own.
4. Run Kismet for five minutes. Confirm a second BSSID appears. In Wireshark, apply `wlan.fc.type == 0 && wlan.fc.subtype == 8 && wlan.ssid == "LabNet-Guest"` and confirm its source address and signal level.
5. On the switch or lab router, inspect the DHCP lease list and ARP cache; identify the new hardware address and the port it occupies.
6. Mitigate: disable that port or apply an 802.1X policy that rejects it, remove the device, and confirm the WIDS inventory returns to baseline.

Verification: you should have two pieces of evidence (a new BSSID and a new wired MAC/port) and a documented rollback. Cleanup: stop Kismet, remove the monitor interface with `sudo iw dev wlan0mon del`, restore `wlan0`, and power off the second AP.

## 11. Limitations and current practice

Passive detection only sees APs whose signal reaches your sensors; a low-power rogue in a corner may be missed. Channel hopping can miss a beacon-heavy but short-lived transmission. Randomised MAC addresses complicate client tracking, not AP tracking, because AP BSSIDs are normally stable. Modern enterprise deployments therefore combine continuous WIDS monitoring, wired NAC, and regular physical audits. This layered approach is the subject of [[Rogue-AP-Detection]] and [[Wireless-Security-Auditing]].

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Adversary-in-the-Middle, Technique T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [CISA — Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
