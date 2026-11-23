---
title: Rogue AP Detection
aliases:
  - Rogue Access Point Detection
  - Unauthorized AP Discovery
  - Wireless AP Detection
tags:
  - wireless-security
  - defense
  - detection
  - rogue-ap
  - monitoring
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rogue AP Detection

> [!info]+ Key idea
>
> A rogue AP is an access point that appears in your RF environment without authorisation. Detection combines wireless observation (scanning for SSIDs, BSSIDs, and signal strength) with wired observation (switch-port MAC addresses, LLDP/CDP, DHCP records), because a rogue AP is both a radio device and a wired host.

> [!warning]+ Scope and legal limit
>
> Detect and investigate only in environments you own or are authorised to monitor. Do not jam, deauthenticate, or transmit toward neighbouring networks; RF interference can violate local law and disrupt innocent users. Containment should be done by disabling a wired port you control, not by attacking the radio.

## Definitions: rogue, unauthorised, and evil twin

Precision matters because the response differs:

- An unauthorised AP is any AP in your RF space that is not managed by you. A nearby coffee shop's AP is usually just that: not a threat to you.
- A rogue AP is an unauthorised AP that is connected to your wired network or otherwise poses a risk to your organisation. The risk is the bridge it creates into your internal network.
- An evil twin is an AP impersonating a legitimate SSID and BSSID to lure clients, described in [[Evil-Twin-Attacks]]. It may not be connected to your wired network at all.

[[Rogue-Access-Points]] and [[Unauthorized-Access-Points]] describe the offensive side and motivations. This note covers detection and response.

## Detection methods

### Wireless-side detection

A monitor-mode adapter passively observes beacons and probe responses. [[Kismet]] is a common tool for this (see [[Wireshark-for-Wireless]] for capture and filters). Useful indicators:

- An SSID identical to yours but a BSSID (the AP's MAC address) you do not recognise.
- A known BSSID with an unexpected SSID or security mode (for example your corporate SSID advertising WPA2 when you use WPA3).
- Signal strength and location that do not match any installed AP.
- An AP advertising your SSID from a channel or band you do not use.
- Unexpected management-frame behaviour, such as deauthentication floods, which [[Wireless-Intrusion-Detection]] detects.

A baseline of authorised SSIDs, BSSIDs, channels, and locations is essential. Without it, every neighbour's AP looks suspicious. Build the baseline from your controller or AP inventory and keep it current.

### Wired-side detection

A rogue AP that bridges to your network is also a wired device. Detect it by:

- Switch-port MAC addresses: a new MAC OUI (the first three bytes of a MAC identifying the manufacturer) matching a wireless bridge, or a MAC that belongs to a known AP but appears on an unexpected port.
- LLDP/CDP (Link Layer Discovery Protocol / Cisco Discovery Protocol): many APs advertise their identity and capabilities on the wired side. Seeing AP-like LLDP data on a port where no AP should be is a strong signal.
- DHCP logs: a new lease with a hostname suggesting an AP, or many leases from one port.
- 802.1X and NAC logs: a device authenticating with an unexpected role. [[NAC-Implementation]] covers the control side.
- ARP and neighbour tables: a single MAC answering for many wireless clients, which is what a NAT-ing rogue AP can look like.

Correlating wireless and wired observations is the key to high-confidence detection. The architecture for this correlation is the wireless IDS deployment described in [[Wireless-Intrusion-Detection]].

```mermaid
flowchart TB
    subgraph RF["RF observation"]
        SENS["Monitor-mode sensors / Kismet"]
        BASE["Authorised AP baseline (SSID, BSSID, channel, location)"]
        SENS --> CMP{"Compare observed APs<br/>with baseline"}
        BASE --> CMP
        CMP -->|"mismatch"| RFALERT["RF alert: unknown or impersonating AP"]
        CMP -->|"match"| OK["Expected AP, no alert"]
    end
    subgraph WIRED["Wired observation"]
        SW["Switch MAC / LLDP / DHCP logs"]
        BASE2["Authorised port and MAC inventory"]
        SW --> CMP2{"New AP-like device<br/>on unexpected port?"}
        BASE2 --> CMP2
        CMP2 -->|"yes"| WALERT["Wired alert: rogue bridge candidate"]
    end
    RFALERT --> CORR["Correlation engine / WIDS"]
    WALERT --> CORR
    CORR --> VERIFY["Investigate: locate device, verify ownership"]
    VERIFY --> CONTAIN["Authorised containment:<br/>disable wired port, remove device"]
    VERIFY --> FP["False positive: neighbour AP, log and tune"]
```

The diagram shows why one source alone is weak. RF-only detection produces many false positives from neighbouring networks. Wired-only detection can miss an evil twin that is not connected to your network. Correlating both yields a high-confidence alert and a safe response path. Note that containment is a wired action (disable a port you control), never a radio attack.

## Practical lab detection with Kismet

Assume Ubuntu 24.04 with a monitor-mode-capable adapter `wlan1` and [[Kismet]] installed. See [[Kismet]] for full installation and options.

```bash
# Put the lab adapter into monitor mode using airmon-ng
sudo airmon-ng check kill
sudo airmon-ng start wlan1

# Confirm monitor mode
iw dev wlan1mon info

# Start Kismet with the lab capture source
sudo kismet -c wlan1mon
```

Then open the Kismet web interface at `http://localhost:2501` and review the device list. Filter or search for your lab SSID and note the BSSID and channel. Compare against your authorised AP baseline. Kismet's alert features can flag deauthentication and other suspicious events; feed those into [[Wireless-Intrusion-Detection]].

> [!warning]+ Access-affecting command
>
> `airmon-ng check kill` stops network-management services (such as NetworkManager and wpa_supplicant) because they can interfere with monitor mode. This will disconnect other interfaces managed by those services. Roll back with `sudo airmon-ng stop wlan1mon` followed by `sudo systemctl start NetworkManager`. Run only on a dedicated lab adapter.

Kismet logs to a KismetDB SQLite file by default. Useful for later analysis and evidence:

```bash
# List Kismet log files (paths depend on version and configuration)
ls -la ~/.kismet/logs/ | head
```

Export or query the database with the `kismetdb` tools if you need to produce a report of observed BSSIDs. Check `kismetdb --help` on your version for exact subcommands.

## Wired-side verification commands

On a Cisco IOS switch, look for the MAC address of a suspected rogue AP and where it is connected:

```cisco
show mac address-table address aabb.ccdd.ee01
show lldp neighbors
show dhcp lease
```

On Linux, inspect the neighbour table and DHCP lease file:

```bash
# Show learned neighbours
ip neigh show

# Show DHCP leases if the lab server is Linux
grep -i "aabb:cc:dd:ee:01" /var/lib/dhcp/dhcpd.leases
```

If a suspected rogue AP's BSSID appears as a wired neighbour on a switch port, you have a strong correlation. Confirm ownership before acting: it may be an authorised AP that was omitted from the inventory.

## Response process

1. Verify: check the authorised AP inventory and physical location. False positives from neighbouring networks are common.
2. Locate: use signal strength triangulation (walking with a client and watching RSSI) and the wired switch port to find the device.
3. Classify: is it an unauthorised neighbour (no action beyond logging), a rogue bridged AP (security incident), or an evil twin (active attack)?
4. Contain: for a wired rogue, disable the switch port you control. For an evil twin, protect clients by enforcing PMF ([[Protected-Management-Frames]]), 802.1X with server-certificate validation ([[Enterprise-Wi-Fi-Security]]), and client education. Do not attempt RF jamming or deauthentication; these are destructive and often illegal.
5. Document: record BSSID, SSID, channel, location, wired port, evidence, and actions in the incident record.
6. Follow up: update the baseline and tune detection thresholds to reduce the same false positive next time.

## Limitations and false positives

- Channel scanning: a single sensor hopping across channels can miss a short-lived AP. Multiple sensors on different channels improve coverage ([[Wireless-Intrusion-Detection]]).
- 5 GHz and 6 GHz: a 2.4 GHz-only adapter will not see APs on other bands. Use hardware that covers all bands you operate.
- Hidden SSIDs: an AP that does not broadcast its SSID may still be discovered through probe responses and client traffic, but detection is harder.
- Neighbouring networks: in dense areas, dozens of foreign APs are normal. A strict baseline plus wired correlation is essential.
- MAC randomisation: some devices randomise MAC addresses, complicating attribution. Focus on fixed AP infrastructure addresses and wired evidence.

## Level 5: enterprise practice

Enterprise wireless LAN controllers and dedicated WIDS products automate this workflow:

- Sensors in every building feed a central correlation engine.
- The system learns an authorised-AP fingerprint (BSSID, SSID, channel, switch port) and alerts on deviations.
- Rogue containment is policy-driven and limited to wired-port shutdown; RF containment is usually disabled for legal reasons.
- Alerts feed a SIEM and are correlated with NAC, DHCP, and identity logs ([[Wireless-Monitoring]]).
- Regular audits validate that the baseline is complete and that sensors cover all bands and floors ([[Wireless-Security-Auditing]]).

## Summary

Rogue AP detection requires both RF and wired visibility: scan your own channels passively with a tool such as Kismet, compare against an authorised AP baseline, and correlate with switch-port, LLDP, and DHCP evidence. Respond by disabling wired ports you control and protecting clients with PMF and 802.1X, never by jamming or attacking radios. Expect false positives from neighbouring networks and tune accordingly.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet documentation](https://www.kismetwireless.net/docs/) — Kismet project, current. Accessed 2026-11-23.
- [Aircrack-ng airmon-ng documentation](https://www.aircrack-ng.org/doku.php?id=airmon-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [Cisco Rogue Access Point detection documentation](https://www.cisco.com/c/en/us/support/wireless/wireless-lan-controller-software/products-installation-and-configuration-guides-list.html) — Cisco, current. Accessed 2026-11-23.
