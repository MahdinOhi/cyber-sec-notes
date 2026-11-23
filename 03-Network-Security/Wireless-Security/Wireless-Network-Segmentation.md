---
title: Wireless Network Segmentation
aliases:
  - WLAN Segmentation
  - SSID to VLAN Mapping
  - Wireless VLAN Design
tags:
  - wireless-security
  - defense
  - vlan
  - segmentation
  - architecture
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Network Segmentation

> [!info]+ Key idea
>
> Wireless segmentation places different groups of clients into different layer-2 and layer-3 networks, then enforces policy between them. The usual model maps staff, guest, and IoT devices to separate VLANs or subnets, with a firewall controlling what each may reach.

> [!warning]+ Scope
>
> Use only lab equipment and private ranges (`192.168.56.0/24`, `10.0.0.0/24`, `172.16.0.0/16`). VLAN and trunk changes can interrupt connectivity, so take a snapshot or save the running configuration before starting.

## Why segmentation matters on Wi-Fi

All clients on one SSID and one VLAN share a broadcast domain. A compromised or careless device can reach every other device in that domain at layer 2, regardless of what the application layer intends. [[Wireless-Network-Segmentation]] applies the general principle in [[Network-Segmentation]] to the wireless medium, where clients are numerous, mobile, and often personally owned.

The goals are:

- Limit the blast radius of a compromised device (a guest laptop cannot scan staff hosts).
- Apply different security policies to different device types (IoT sensors may need only a single server, guests need only internet).
- Reduce broadcast and multicast noise by shrinking each layer-2 domain.
- Make monitoring and incident response more precise, because an identity maps to a known segment.

[[Network-Defense-in-Depth]] and [[Security-Zones]] explain the underlying design principles; this note implements them for WLANs.

## SSID-based versus RADIUS-based segmentation

There are two common ways to place a client into the right segment:

| Method | How it works | Advantages | Disadvantages |
|---|---|---|---|
| SSID-to-VLAN mapping | Each SSID is statically mapped to one VLAN on the AP or controller | Simple, easy to troubleshoot | Each SSID costs airtime; many SSIDs reduce performance |
| Dynamic VLAN assignment | RADIUS returns a VLAN attribute after 802.1X authentication ([[RADIUS-Configuration]]) | One SSID, many roles; policy centralised | Requires working 802.1X and correct attributes; harder to debug |

Many networks use a hybrid: a few SSIDs (staff, guest, IoT), with dynamic VLANs inside the staff SSID for different user groups. Keep the total SSID count low, commonly three or four, because each SSID transmits its own beacons and consumes airtime. [[Wireless-Channels]] and [[Frequency-Bands]] explain why airtime is a finite resource.

## Topology and VLAN plan

A lab plan might use:

| VLAN | Subnet | Purpose | SSID |
|---|---|---|---|
| 1 | `10.0.1.0/24` | Native / unused (not for clients) | none |
| 10 | `10.0.10.0/24` | Staff | `Lab-Staff` |
| 20 | `10.0.20.0/24` | Guest | `Lab-Guest` |
| 30 | `10.0.30.0/24` | IoT devices | `Lab-IoT` |
| 99 | `10.0.99.0/24` | Management (AP admin, RADIUS) | none |

The AP connects to a switch port configured as a trunk carrying VLANs 10, 20, 30, and 99. The AP's management IP lives in VLAN 99. The wifi client traffic is tagged with the VLAN of its SSID. A firewall or layer-3 switch routes between VLANs with explicit policy.

> [!important]+ Native VLAN hygiene
>
> Do not put client traffic on the native (untagged) VLAN. Use an unused VLAN as the native VLAN on trunks and disable DTP (Dynamic Trunking Protocol) on switch ports facing APs. This prevents [[VLAN-Hopping]]-style abuse and is a standard switch-hardening practice.

## Switch configuration (Cisco IOS style)

Assume a Cisco IOS 15.x switch port `GigabitEthernet0/1` connected to the AP. The interface is a trunk carrying the required VLANs, with an unused native VLAN:

```cisco
! Configure the AP-facing port as a trunk
interface GigabitEthernet0/1
 description LAB-AP-TRUNK
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 spanning-tree portfast trunk
 no shutdown
```

Explanation:

- `switchport mode trunk` makes the port carry multiple VLANs with 802.1Q tags.
- `switchport trunk native vlan 999` sets an unused VLAN as native, so untagged frames cannot land in a client VLAN.
- `switchport trunk allowed vlan 10,20,30,99` restricts the trunk to the VLANs in use, reducing the chance of an unexpected VLAN reaching the AP.
- `switchport nonegotiate` disables DTP, preventing the port from negotiating trunking with a connected device.
- `spanning-tree portfast trunk` is appropriate only on a port connected to a known AP, not to another switch. Using it on the wrong port can create a loop.

To verify on the switch:

```cisco
show interfaces trunk
show vlan brief
show running-config interface GigabitEthernet0/1
```

Illustrative output:

```text
# Example output (illustrative), Cisco IOS 15.x
Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/1       10,20,30,99
```

Rollback:

```cisco
interface GigabitEthernet0/1
 no switchport trunk allowed vlan
 switchport mode access
 switchport access vlan 1
```

> [!warning]+ Access-affecting change
>
> Changing a trunk's allowed VLAN list or native VLAN can immediately black-hole all wireless clients behind that AP. Confirm which port the AP is on, schedule a maintenance window, and keep a console connection. Apply changes to one AP at a time.

## AP configuration (hostapd BSS sections)

A Linux AP can expose multiple SSIDs on one radio using multiple BSS sections. An excerpt:

```ini
# /etc/hostapd/hostapd.conf - multi-SSID lab AP (excerpt)
interface=wlan0
driver=nl80211

# Staff SSID: enterprise authentication via RADIUS
ssid=Lab-Staff
ieee8021x=1
auth_server_addr=10.0.0.10
auth_server_shared_secret=Lab-Only-Password-123
wpa=2
wpa_key_mgmt=WPA-EAP
ieee80211w=2

# Guest SSID: separate BSS
bss=wlan0_0
ssid=Lab-Guest
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
ap_isolate=1

# IoT SSID: separate BSS with its own key
bss=wlan0_1
ssid=Lab-IoT
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
```

To map each BSS to a VLAN, the AP and its bridge must be configured to tag traffic appropriately. Available options depend on the driver and `hostapd` version (for example VLAN-tagged interfaces or `vlan_file` for per-user VLANs). Verify the exact options in the `hostapd.conf` example for your build, then confirm the result on the wired side rather than assuming the tag is correct. Useful checks:

```bash
# Show bridge VLAN membership on the AP
bridge vlan show

# Show the interfaces present
ip link show
```

## Firewall policy between segments

Segmentation is only meaningful if traffic between VLANs is controlled. A default-deny inter-VLAN policy is the starting point; add only the required flows:

- Guest (VLAN 20) to internet: allowed on web ports only; staff and management denied ([[Guest-Network-Isolation]]).
- IoT (VLAN 30) to a specific lab server: allowed on the required port only; all other destinations denied.
- Staff (VLAN 10) to internal services: allowed according to policy; management access restricted to the admin subnet.
- Management (VLAN 99): reachable only from an authorised admin network.

The nftables example in [[Guest-Network-Isolation]] demonstrates the pattern. Apply equivalent rules on your lab firewall and verify with `nft list ruleset` or the vendor equivalent.

## Verification and troubleshooting

| Check | Command / method | Expected |
|---|---|---|
| SSIDs broadcast | `iw dev wlan0 scan` or a client scan | All three lab SSIDs visible |
| Client in right VLAN | DHCP address and `ip route` on client | Address from expected subnet |
| Trunk carries VLANs | `show interfaces trunk` (Cisco) | Allowed VLAN list correct |
| Inter-VLAN policy | `ping` / `curl` between test clients | Allowed flows work, denied flows fail |
| Management isolated | Attempt AP admin from guest | Blocked |

Common problems:

- Client gets no DHCP address: VLAN tag mismatch between AP and switch, or DHCP not listening on that VLAN.
- Client gets the wrong subnet: SSID mapped to the wrong VLAN, or RADIUS returned an unexpected VLAN attribute.
- Inter-VLAN traffic unexpectedly allowed: firewall rules are on the wrong interface or an allow rule is too broad.
- High airtime or slow roaming: too many SSIDs. Consolidate roles using dynamic VLAN assignment instead of adding more SSIDs.

## Level 5: large-scale design

Enterprise WLANs often replace flat VLAN trunks with overlay designs:

- VXLAN (Virtual Extensible LAN, RFC 7348) carries VLAN-equivalent segments across a layer-3 underlay, allowing a consistent guest or staff segment across multiple buildings.
- A wireless controller or management platform pushes the SSID-to-segment mapping to all APs, so policy is consistent and auditable.
- Identity-driven segmentation ([[Zero-Trust-Network-Architecture]]) ties the segment to the authenticated identity rather than a static SSID.
- Microsegmentation applies policy per device, reducing reliance on broad VLANs.

These designs add complexity and require careful failure planning. The underlying principle is unchanged: separate trust groups, enforce policy at a boundary, and verify from the client's perspective.

## Summary

Wireless segmentation groups clients into separate VLANs or overlays and enforces policy between them. Use a small number of SSIDs, map each to a dedicated VLAN, harden the AP-facing trunk, keep management traffic isolated, and apply a default-deny inter-VLAN firewall. Use RADIUS dynamic VLAN assignment where identity-driven placement is needed. Verify with client-side tests, switch output, and firewall rules, and keep a rollback for trunk changes.

## References

- [IEEE 802.1Q: Bridges and Bridged Networks](https://standards.ieee.org/ieee/802.1Q/7510/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [Cisco Catalyst switch configuration documentation](https://www.cisco.com/c/en/us/support/switches/catalyst-9000-series-switches/products-installation-and-configuration-guides-list.html) — Cisco, current. Accessed 2026-11-23.
- [RFC 7348: Virtual eXtensible Local Area Network (VXLAN)](https://www.rfc-editor.org/rfc/rfc7348) — IETF, 2014. Accessed 2026-11-23.
