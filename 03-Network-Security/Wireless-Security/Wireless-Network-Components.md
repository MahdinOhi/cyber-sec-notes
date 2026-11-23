---
title: Wireless Network Components
aliases:
  - WLAN Components
  - Wi-Fi Hardware Components
tags:
  - network-security
  - wireless
  - hardware
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Network Components

> [!info]+ Key idea
>
> A wireless network is more than a radio and a password. It is a system of radios, access points, controllers, switches, authentication servers, and client software. Knowing what each component does and where it is trusted lets you configure and defend the whole path rather than one device.

---

## 1. Overview of a complete WLAN

A small home network may contain a single device that acts as AP, router, switch, firewall, and DHCP server. An enterprise network separates these functions into distinct components. The separation matters for security because each component enforces a different boundary.

```mermaid
flowchart LR
    CLIENT["Client STA - laptop with Wi-Fi NIC"]
    AP["Access Point - radio and bridge"]
    SWITCH["PoE switch - distribution system"]
    WLC["Wireless LAN Controller - optional"]
    RADIUS["RADIUS server - AAA"]
    DHCP["DHCP and DNS servers"]
    FW["Firewall and internet router"]
    MON["WIDS - monitoring sensor"]

    CLIENT -->|"radio"| AP
    AP -->|"Ethernet"| SWITCH
    SWITCH --> WLC
    WLC --> RADIUS
    SWITCH --> DHCP
    SWITCH --> FW
    MON -.->|"monitor mode capture"| AP
```

The diagram shows the typical enterprise path. A client reaches the AP by radio. The AP connects over Ethernet to a Power over Ethernet (PoE, a technology that supplies electrical power over the Ethernet cable) switch. Configuration and policy may come from a wireless LAN controller. Authentication is delegated to a RADIUS server. Address assignment comes from DHCP. Traffic to other networks passes a firewall. A wireless intrusion detection system (WIDS, a sensor that watches the radio spectrum for attacks) observes the AP from the side.

---

## 2. Client-side components

Wireless client hardware and software determine which security features a user can actually use.

- Wireless NIC: the radio interface in the client. Its chipset and driver determine supported bands, channel widths, and security features. Some drivers do not support monitor mode, which matters for lab work.
- Supplicant: the software on the client that performs 802.1X authentication. On Linux this is commonly `wpa_supplicant`; on Windows and macOS it is built into the operating system. The supplicant handles EAP exchanges and the 4-Way Handshake. See [[wpa_supplicant]] and [[IEEE-802.1X]].
- Connection manager: the part of the operating system that selects a network, stores saved credentials, and handles roaming. Saved SSIDs and passwords are a security asset: a lost laptop may reveal a PSK.
- Certificates: in enterprise networks the client may hold a client certificate for EAP-TLS. The private key must be protected by the operating system's certificate store or a hardware token.

A client may support WPA3 but still connect with WPA2 if its configuration allows both. Confirming the actual negotiated security requires inspecting the link, for example with `iw dev wlan0 link` on Linux or the Wi-Fi properties dialog on Windows.

---

## 3. Access points

An access point contains a radio, a MAC implementation, a bridge to the wired side, and management software. APs are classified by how they are managed.

- Autonomous (fat) AP: runs the full software stack locally, including security policy and, in some cases, a RADIUS server. Common in homes and small offices. [[Wireless-Access-Points]] covers these in detail.
- Controller-based (thin) AP: handles only radio functions and forwards management to a central wireless LAN controller (WLC). The controller pushes configuration, manages channels and power, and terminates 802.1X in some designs.
- Cloud-managed AP: similar to controller-based, but the management plane runs in a vendor cloud service. This changes the trust boundary: configuration and telemetry leave the organisation.
- Mesh AP: extends coverage using wireless links between APs. Mesh introduces additional hops and requires secure backhaul.

An AP typically supports multiple SSIDs, each mapped to a different VLAN. This lets a guest network and a corporate network share the same radios while remaining separated at layer 2. The separation is only as good as the AP's configuration and the VLAN trunk to the switch.

PoE is worth calling out in security terms: the AP draws power from the switch, so physical control of the switch port controls the AP. An attacker with physical access to an unused wall port can plug in a rogue AP and join the internal VLAN, bypassing wireless security completely. Port security and 802.1X on wired ports mitigate this.

---

## 4. Authentication and identity components

In personal mode, the AP itself checks the pre-shared key. In enterprise mode, authentication is delegated.

- RADIUS server: an Authentication, Authorization, and Accounting (AAA, a framework for managing who may access a network, what they may do, and logging their activity) server. It validates user or machine credentials and returns an Access-Accept or Access-Reject. See [[RADIUS]].
- Certificate authority (CA): issues digital certificates used by EAP-TLS and by server validation inside PEAP or EAP-TTLS. Clients trust the CA to verify the RADIUS server's identity.
- Identity store: the user database, often LDAP or Active Directory, against which credentials are checked.
- AAA proxy: forwards authentication requests between organisations, for example in eduroam-style roaming federations.

These components form a chain of trust. If a client does not validate the RADIUS server's certificate, an attacker can present a fake server and harvest credentials. This is one of the most common enterprise Wi-Fi misconfigurations; see [[Enterprise-Wi-Fi-Authentication]].

---

## 5. Network infrastructure components

- Distribution switch: connects APs and carries client VLANs. Switch configuration determines whether wireless clients can reach sensitive segments.
- Router or firewall: provides the default gateway and enforces policy between the wireless VLAN and other networks.
- DHCP server: assigns IP addresses to clients. A rogue DHCP server on the wireless VLAN is a classic attack; DHCP snooping on the switch is the defence.
- DNS server: resolves names for clients. Wireless clients are as vulnerable to DNS spoofing as wired clients.
- Controller: centralises RF management, firmware, and policy. A compromised controller is a high-impact event because it can reconfigure every AP.

> [!important]+ The AP is part of your security boundary
>
> A wireless client that associates successfully appears on the wired VLAN as a normal device. If the AP bridges clients directly into the server VLAN, no amount of WPA3 strength prevents lateral movement after a compromised credential. Place clients in a dedicated VLAN and filter traffic at the firewall.

---

## 6. Monitoring and operational components

- WIDS/WIPS: a Wireless Intrusion Detection/Prevention System uses sensors in monitor mode to detect rogue APs, deauthentication floods, and evil twins. A WIPS can also inject frames to block them, which must be used carefully to avoid disrupting legitimate devices.
- Spectrum analyser: identifies non-Wi-Fi interference such as microwave ovens or cordless phones.
- Logging and SIEM: APs, controllers, and RADIUS servers produce logs that are valuable for investigation. RADIUS Access-Reject entries, for example, reveal password-guessing attempts.
- Configuration management: firmware versions and AP configurations must be tracked. A single AP running old firmware can be the weakest link in an ESS.

---

## 7. Inspecting the components in a lab

The following commands work on a Linux lab machine and your own AP. They observe only.

```bash
# List wireless interfaces and the driver in use (requires sysfs access)
ls -l /sys/class/net/wlan0/device/driver

# Show the driver and firmware version for your wireless NIC
ethtool -i wlan0

# Show the currently associated AP, its BSSID, channel, and signal
iw dev wlan0 link

# Show which SSIDs and security suites your radio currently observes from your own AP
iw dev wlan0 scan | grep -E '^BSS |SSID:|freq:|RSN:|WPA:|WPA2|SAE'
```

`ethtool -i` reports the driver name and firmware version, which tells you whether features such as WPA3 SAE or monitor mode are likely to be supported. `iw dev wlan0 link` confirms the BSSID you are connected to, so you can verify you are inspecting your own AP. The scan output is passive; do not act on information about other networks.

On a Linux AP running `hostapd`, check which components are active:

```bash
# Show the hostapd process and the configuration file it is using
ps -ef | grep '[h]ostapd'

# Show the hostapd configuration (on your own AP)
cat /etc/hostapd/hostapd.conf
```

A typical lab `hostapd.conf` for WPA2-Personal contains `interface=wlan0`, `driver=nl80211`, `ssid=Lab-AP`, `hw_mode=g`, `channel=6`, `wpa=2`, `wpa_key_mgmt=WPA-PSK`, `wpa_passphrase=Lab-Only-Password-123`, and `rsn_pairwise=CCMP`. Each of these lines maps to a component described above: the interface, the radio driver, the SSID, the band and channel, the security mode, the key management suite, the credential, and the cipher. [[hostapd]] explains the full configuration.

---

## 8. Failure scenarios and design trade-offs

Several failure modes follow directly from the component layout.

- If the RADIUS server is unreachable, new enterprise clients cannot authenticate. Existing sessions may continue until rekey. Redundant servers and careful timeouts are required.
- If the controller is down, controller-based APs may continue operating in a degraded local mode or may stop serving clients entirely, depending on the product. Test this in a lab.
- If DHCP is exhausted, clients associate and authenticate but receive no address, producing a confusing "connected, no internet" state.
- If one AP in an ESS is misconfigured with weaker security, clients may preferentially roam to it. Consistent configuration and WIDS detection are essential.
- If a client's supplicant is configured to validate no server certificate, the whole enterprise authentication chain collapses even though every server-side component is correct.

---

## 9. Summary

A WLAN is a chain of components: client NIC and supplicant, AP radio and bridge, distribution switch, controller, RADIUS server and certificate authority, DHCP/DNS, firewall, and monitoring sensors. Each component has its own trust boundary and failure mode. Security is only as strong as the weakest link, so configuration and verification must cover all of them, not just the SSID password.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [hostapd: IEEE 802.11 AP and IEEE 802.1X/WPA/WPA2/EAP authenticator](https://w1.fi/hostapd/) — Jouni Malinen and contributors, current. Accessed 2026-11-23.
- [wpa_supplicant: IEEE 802.11i/WPA supplicant](https://w1.fi/wpa_supplicant/) — Jouni Malinen and contributors, current. Accessed 2026-11-23.
- [FreeRADIUS documentation](https://freeradius.org/documentation/) — FreeRADIUS Project, current. Accessed 2026-11-23.
