---
title: Unauthorized Access Points
aliases:
  - Shadow Wi-Fi
  - Unsanctioned AP
  - Wireless Shadow IT
tags:
  - network-security
  - wireless-security
  - asset-management
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Unauthorized Access Points

> [!info]+ Key idea
>
> An unauthorised access point is any wireless AP operating on your premises or connected to your network that is not in the approved inventory. It may be attacker-placed or simply an employee's personal router or hotspot. The governance problem is the same: an unmanaged radio creates an unmonitored path into the network.

> [!warning]+ Authorized use only — own equipment and inventory
>
> Audit and test only access points you own, on a lab network you control, or prepared captures. Never scan, probe, or deauthenticate nearby or third-party networks. [[Rogue-Access-Points]] covers the attacker-placed variant in detail; this note focuses on discovery, inventory, and governance of all unapproved radios.

## 1. Scope and how this differs from rogue APs

It is useful to separate two overlapping ideas:

- [[Rogue-Access-Points]]: an AP deliberately placed by an attacker to create a backdoor or support an attack such as an [[Evil-Twin-Attacks|evil twin]]. The emphasis is on the attack mechanism and wired bridging.
- Unauthorised AP (this note): any AP not approved by the organisation, regardless of intent. The emphasis is on inventory, discovery workflow, policy, and removal. A forgotten personal router and a malicious device are both unauthorised, and both must be found.

The device's operating mode changes the wired evidence. A personal router in NAT mode hides all of its wireless clients behind one MAC address and hands out addresses from its own DHCP pool, which may conflict with the lab range. A device in bridge mode exposes each wireless client as a separate MAC on the switch port. A repeater or range extender first appears as a wireless client of the legitimate AP and then as an AP in its own right. Recognising these patterns turns a confusing set of ARP entries into a clear finding: one switch port with many MAC addresses points to a NATting router, while many ports showing the same unknown wireless MAC suggest a repeater.

Sources include employee-owned routers brought in for better signal, mobile phones acting as hotspots, Wi-Fi Direct or software AP features, range extenders, and devices installed by contractors. Even a correctly configured AP becomes unauthorised if it is connected to the wrong VLAN or placed outside the physical security boundary. NIST SP 800-153 treats unauthorised APs as a key WLAN risk and recommends both technical detection and periodic scans.

## 2. Prerequisites and related notes

Read [[Wireless-Access-Points]], [[SSID-and-BSSID]], [[Rogue-Access-Points]], [[Wireless-Reconnaissance]], [[Rogue-AP-Detection]], [[Wireless-Security-Auditing]], and [[Wireless-Monitoring]] first.

## 3. What evidence an unauthorised AP produces

Every AP must announce itself to be useful, and that announcement is observable in the clear.

| Observable | Frame or source | Field | Why it matters |
|---|---|---|---|
| Beacon | type 0, subtype 8 | `wlan.bssid`, `wlan.ssid`, channel, RSN IE | Reveals identity and security mode |
| Probe Response | type 0, subtype 5 | `wlan.ssid`, `wlan.bssid` | Confirms the AP answers for a name |
| Association Response | type 0, subtype 1 | Status, AID | Shows clients are actually using it |
| WPS Information Element | Beacon | WPS IE | May indicate a consumer device with WPS (see [[WPS-Weaknesses]]) |
| Wired MAC address | Switch/DHCP logs | Source MAC, port | Locates the physical device |
| OUI | First 3 octets of BSSID | Vendor code | Hints at the manufacturer |

Normal behaviour: every AP heard corresponds to an inventory entry with an approved BSSID, SSID, channel, and physical location. Abnormal behaviour: an extra BSSID, an approved SSID from an unexpected BSSID, a consumer-device OUI where only enterprise APs are deployed, or an AP whose signal suggests a location outside the building.

The Frame Control field of these management frames has type bits `00`, with subtype `1000` for a beacon or `0101` for a probe response. The `Protected Frame` bit is not set on these frames, so their contents are readable even when the network's data traffic is encrypted by [[WPA2]] or [[WPA3]].

## 4. Discovery workflow

A structured audit is more effective than an occasional scan:

1. Build the approved inventory: BSSID, SSID, channel, OUI, location, and switch port for every sanctioned AP.
2. Capture beacons with a monitor-mode adapter on each channel in use, using [[Kismet]] or a Wireshark capture with `wlan.fc.type == 0 && wlan.fc.subtype == 8`.
3. Compare heard BSSIDs with the inventory; flag unknowns and duplicate SSIDs.
4. Correlate with wired evidence: DHCP leases, ARP caches (`ip neigh`, `arp -a`), and switch MAC tables. A new hardware address on a user port suggests a personal router.
5. Locate by signal strength: walk the floor with a WIDS or signal meter; the source grows stronger as you approach.
6. Verify authorisation with the device owner before removal; document the finding.
7. Remove or register the device, update the inventory, and re-scan to confirm the baseline is restored.

```mermaid
flowchart TD
    A[Approved AP inventory] --> B[Monitor-mode capture on all channels]
    B --> C[List of heard BSSIDs and SSIDs]
    C --> D{Compare with inventory}
    D -- "Matches" --> E[Baseline confirmed]
    D -- "Unknown BSSID" --> F[Correlate with DHCP and switch port]
    F --> G[Locate by signal strength]
    G --> H[Verify owner and purpose]
    H --> I[Remove or formally register device]
    I --> A
```

The loop at the end is important: an inventory that is not updated after remediation will produce the same finding next month.

## 5. Normal versus abnormal behaviour and weaknesses

Normal: a stable set of APs on planned channels, each with a known BSSID and consistent signal strength. Abnormal: new BSSIDs, duplicate SSIDs, unexpected channels, WPS enabled where it should be disabled, or an AP that appears and disappears (a mobile hotspot). The underlying weakness is that neither 802.11 nor typical wired switch configurations verify that a radio is approved before it operates.

Impact: unmanaged access paths that bypass firewall and authentication controls, exposure of internal services, credential interception if clients join the device, interference with the legitimate WLAN ([[Wireless-Denial-of-Service]]), compliance failures, and difficulty investigating incidents because the device produces no central logs.

## 6. Detection methods

Wireshark filters applied to your own audit capture:

```text
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.ssid == "LabNet"
wlan.bssid == 00:11:22:33:44:55
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
wlan.fc.type == 0 && wlan.fc.subtype == 5
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

The beacon filter lists all APs; group by `wlan.bssid` and compare with your inventory. `wlan.ssid` groups by name, so a name appearing under two BSSIDs is a red flag. `wlan.bssid` and `wlan.sa` let you focus on a suspected device. The probe-response filter confirms which names an AP answers for, including hidden SSIDs. The `wlan.da` filter narrows frames to a specific recipient, and the deauthentication filter (subtype 12) can reveal an unapproved AP that actively disrupts clients.

Monitor mode is required because managed adapters do not expose all beacons. Channel selection matters: a 2.4 GHz audit should check channels 1, 6, and 11 at minimum, and 5/6 GHz deployments require checking their channels too. A hopping adapter covers more ground but may miss an AP that transmits briefly; a locked adapter per channel is more thorough. [[Kismet]] automates this by hopping and inventorying devices, and it can alert on new BSSIDs once a baseline is established.

## 7. Prevention and mitigation

- Maintain a formal wireless inventory and change process; register every AP with BSSID, SSID, channel, location, and owner.
- Use wired 802.1X and NAC so an unauthorised device cannot obtain network access (see [[802.1X-Deployment]] in the Network-Defenses domain).
- Enable switch port security to limit the number of MAC addresses per port; a personal router with NAT often exposes several.
- Deploy WIDS monitoring ([[Wireless-Intrusion-Detection]]) and conduct periodic physical walks.
- Configure client devices through managed profiles so they join only approved SSIDs (see [[Client-Misconfiguration]]).
- Segment wireless traffic with [[Wireless-Network-Segmentation]] and [[Guest-Network-Isolation]] so an unauthorised AP has limited reach.
- Publish and enforce a policy prohibiting personal APs and hotspots on corporate networks.

Mitigation after discovery: disable the switch port, confirm ownership, remove or register the device, rotate any credentials that may have crossed it, and update the inventory. Avoid deauthenticating clients that are not yours.

## 8. Defensive detection and mitigation exercise

Objective: audit your lab for unauthorised APs, then prove the inventory process catches a newly added device.

1. Document an approved inventory for your lab: one AP with SSID `LabNet`, channel 6, known BSSID, and known switch port.
2. Run [[Kismet]] on a monitor-mode adapter for ten minutes, or capture with `sudo tshark -i wlan0mon -w /tmp/lab-ap-audit.pcapng` while cycling through your lab's channels.
3. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 8`. List every distinct `wlan.bssid` and `wlan.ssid` and mark each as approved or unknown.
4. Connect a second AP you own to a different lab port (for example SSID `LabNet-Extra` on channel 11). This is your simulated unauthorised device. Repeat the capture and confirm a new BSSID appears in the beacon list.
5. Correlate: inspect DHCP leases and the switch MAC table to identify the new device's wired port and hardware address. Walk to the device and confirm its location by signal strength.
6. Mitigate: disable the port or remove the device, update the inventory with the finding, and re-scan to confirm the baseline is restored.
7. Produce a short audit report: approved inventory, discovered devices, correlation evidence, and remediation action.

Verification: two beacon inventories (before and after), a wired-port correlation, and a documented cleanup. Cleanup: stop Kismet or TShark, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and power down the second AP.

## 9. Limitations and current practice

A low-power personal hotspot might transmit only when in use, so a short scan can miss it. APs with hidden SSIDs still send beacons with an empty SSID field; the BSSID remains visible. Client MAC randomisation does not hide APs. Continuous WIDS monitoring plus scheduled physical audits is the reliable combination. As WPA3 and 6 GHz become standard, management-frame protection improves, but an unauthorised AP with legitimate credentials remains a governance problem rather than a purely technical one.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [CISA — Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Adversary-in-the-Middle, Technique T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
