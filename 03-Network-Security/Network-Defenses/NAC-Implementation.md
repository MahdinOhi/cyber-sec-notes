---
title: NAC Implementation
aliases:
  - Network Access Control Implementation
  - 802.1X Deployment
tags:
  - network-security
  - nac
  - 802.1x
  - identity
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# NAC Implementation

> [!info]+ Key idea
>
> Network Access Control (NAC) decides whether a device is allowed onto the network at all. Implementation usually means 802.1X at the switch port, a RADIUS server that checks identity and device health, and a policy that places approved devices into the right VLAN.

## What NAC does

Most network controls act after a device is connected. NAC acts at connection time. When a cable is plugged in or a wireless client associates, NAC checks who or what the device is, verifies its credentials and optionally its health, and only then grants network access. A failed check leaves the port in a restricted state.

NAC is introduced conceptually in `Network-Access-Control.md` in Security-Fundamentals; this note covers implementation with IEEE 802.1X and RADIUS. It is a practical foundation for [[Zero-Trust-Network-Architecture]] because it makes identity, not the physical port, the basis of access.

## Components and roles

An 802.1X implementation has three roles defined by the IEEE 802.1X standard.

- Supplicant: the client software on the device that wants access, such as `wpa_supplicant` on Linux or the built-in supplicant in Windows.
- Authenticator: the network device controlling the port, usually a switch or wireless access point. It blocks normal traffic until authentication succeeds.
- Authentication server: a RADIUS server (RFC 2865) that validates credentials and returns an authorization result.

```mermaid
sequenceDiagram
    participant S as Supplicant (device)
    participant A as Authenticator (switch)
    participant R as RADIUS server

    S->>A: EAPOL-Start
    A->>S: EAP-Request/Identity
    S->>A: EAP-Response/Identity
    A->>R: Access-Request (credentials)
    R->>A: Access-Accept + VLAN assignment
    A->>S: EAP-Success
    Note over A: Port authorized, device in assigned VLAN
```

The diagram shows the basic exchange. EAPOL (EAP over LAN) carries authentication messages between the device and switch; the switch encapsulates them in RADIUS messages to the server. On success the server may return attributes that assign a VLAN or an access list, which is how NAC integrates with [[Internal-Network-Segmentation]].

## Authentication methods

Common EAP (Extensible Authentication Protocol) methods include:

- EAP-TLS (RFC 5216), which uses client certificates and is the strongest common method;
- PEAP with MSCHAPv2, widely deployed with a server certificate and username/password;
- EAP-TTLS, similar tunneled approach.

EAP-TLS is preferred where certificate management is available because it resists password phishing and credential theft. The choice affects both security and operational effort.

## MAB and fallback

Not every device can run a supplicant: printers, sensors, and appliances often cannot. MAC Authentication Bypass (MAB) lets the switch use the device's MAC address as a credential, checked against the RADIUS server. MAB is weak because MAC addresses can be spoofed (see [[MAC-Spoofing]] in Network Attacks), so it should place devices in a restricted VLAN with only the ports they need.

A guest or failed-auth VLAN is another fallback. Unknown devices get internet-only access or no access at all, rather than full internal connectivity.

## Implementation example: Cisco switch 802.1X

The following is a representative lab configuration for Cisco IOS 15.x. Replace addresses with your lab values.

```cisco
! Purpose: enable 802.1X with RADIUS on a lab access switch (Cisco IOS 15.x)
aaa new-model
aaa authentication dot1x default group radius
aaa authorization network default group radius
!
radius server LAB-RADIUS
 address ipv4 192.168.56.30 auth-port 1812 acct-port 1813
 key Lab-Only-Password-123
!
dot1x system-auth-control
!
interface GigabitEthernet1/0/10
 switchport mode access
 dot1x port-control auto
 spanning-tree portfast
```

Explanation: `aaa new-model` enables the authentication framework. The authentication and authorization lists point to the RADIUS server. `dot1x system-auth-control` enables 802.1X globally. On the interface, `dot1x port-control auto` makes the port require authentication, and PortFast lets an authorized port start forwarding quickly.

Verification commands:

```cisco
show dot1x all summary
show dot1x interface GigabitEthernet1/0/10 details
test aaa group radius labuser Lab-Only-Password-123 new-code
```

A successful test shows `Authentication successful`. counters in `show dot1x statistics` reveal authentication attempts and failures.

> [!warning]+ Access-affecting configuration
>
> Enabling `dot1x port-control auto` on a port that a device currently uses can disconnect it. In a lab, configure one test port first, keep console access, and prepare the rollback: `no dot1x port-control auto` on the interface and `no dot1x system-auth-control` globally. Ensure the RADIUS server is reachable before enabling enforcement, or authorized users will be denied.

## RADIUS and VLAN assignment

The RADIUS server can return tunnel attributes that tell the switch which VLAN to assign. For example, a user in the engineering group might receive VLAN 20, while a failed authentication or MAB device is placed in VLAN 50 (guest). This dynamic assignment means a device gets different access depending on who authenticated, even on the same physical port.

In a lab, FreeRADIUS is a common choice. Its users file can map a test account to a VLAN with entries such as `Tunnel-Type = VLAN`, `Tunnel-Medium-Type = IEEE-802`, and `Tunnel-Private-Group-Id = 20`. Consult the FreeRADIUS documentation for exact syntax, which varies by version.

## Windows and Linux supplicant configuration

On Windows, 802.1X is configured through network adapter properties or by policy (Group Policy). On Linux with NetworkManager:

```bash
# Purpose: configure a lab 802.1X wired connection (Ubuntu 24.04, NetworkManager)
nmcli con add type ethernet con-name lab-dot1x ifname eth0 \
  802-1x.eap tls \
  802-1x.identity labuser \
  802-1x.ca-cert /etc/ssl/certs/lab-ca.pem \
  802-1x.client-cert /etc/ssl/certs/lab-client.pem \
  802-1x.private-key /etc/ssl/private/lab-client.key
nmcli con up lab-dot1x
```

The command creates a connection using EAP-TLS with a client certificate. Replace certificate paths with your lab files. Verify with `nmcli -f 802-1x con show lab-dot1x` and check switch logs for a successful authentication event.

## Attack surface and limitations

NAC is powerful but not complete.

- MAB is spoofable; use it only with restrictive VLANs.
- A rogue access point or switch that does not enforce 802.1X bypasses NAC entirely; use port security and switch management policies.
- 802.1X authenticates at connection time; it does not continuously validate the device. Pair it with monitoring.
- Certificate-based EAP requires a sound PKI; a compromised CA undermines the system.
- Device health checks depend on the supplicant reporting accurately; a compromised endpoint can lie unless attestation is used.

## Verification checklist

1. Connect an authorized test device and confirm it lands in the correct VLAN.
2. Connect an unknown device and confirm it is denied or placed in guest VLAN.
3. Attempt MAB with a spoofed MAC in the lab and confirm restrictions hold.
4. Check RADIUS logs for authentication events and returned attributes.
5. Test rollback by disabling 802.1X on the port and confirming normal access returns.

## References

- [IEEE 802.1X-2020: Port-Based Network Access Control](https://standards.ieee.org/ieee/802.1X/6844/) — IEEE, 2020. Accessed 2026-11-23.
- [RFC 2865: Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865) — IETF, June 2000. Accessed 2026-11-23.
- [RFC 5216: The EAP-TLS Authentication Protocol](https://www.rfc-editor.org/rfc/rfc5216) — IETF, March 2008. Accessed 2026-11-23.
- [Cisco: 802.1X Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_8021x/configuration/15-mt/sec-usr-8021x-15-mt-book.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [FreeRADIUS Documentation](https://freeradius.org/documentation/) — FreeRADIUS project, current. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
