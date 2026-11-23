---
title: Network Access Control
aliases:
  - NAC
  - 802.1X Network Admission
tags:
  - network-security
  - fundamentals
  - access-control
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Access Control

> [!info]+ Key idea
>
> Network access control decides whether a device may join the network and with what privileges. IEEE 802.1X authenticates the device or user at the switch port before network access is granted; NAC adds posture checks and quarantine for non-compliant devices.

## Why admission control exists

A firewall cannot protect the network from a device that is allowed to connect and then attacks its neighbours from inside. [[Network-Access-Control]] complements segmentation: the first decides who enters, the second limits where they can go afterwards. Together they implement the identity-centric access described in [[Zero-Trust-Architecture]].

Without admission control, any device that can reach a switch port or an access point gets Layer 2 connectivity immediately. Dynamic Host Configuration Protocol offers it an address ([[DHCP]]), ARP lets it talk to neighbours ([[ARP]]), and the network assumes it is legitimate. That assumption is the implicit trust discussed in [[Network-Trust-Boundaries]].

## The 802.1X architecture

IEEE 802.1X is a standard for port-based network access control. It defines three roles:

| Role | Location | Responsibility |
|---|---|---|
| Supplicant | The client device | Runs an 802.1X client and supplies credentials or a certificate |
| Authenticator | The switch or access point | Controls the port; blocks network traffic until authentication succeeds |
| Authentication server | Usually a RADIUS server | Validates credentials and tells the authenticator what access to grant |

The protocol between supplicant and authenticator is EAP over LAN (EAPOL). The authenticator encapsulates those messages in RADIUS and sends them to the authentication server. Until success, the port permits only EAPOL traffic, so the supplicant cannot reach ordinary network services.

```mermaid
sequenceDiagram
    participant S as "Supplicant<br/>laptop or device"
    participant A as "Authenticator<br/>switch port"
    participant R as "Authentication server<br/>RADIUS"
    S->>A: "EAPOL-Start"
    A->>S: "EAP-Request Identity"
    S->>A: "EAP-Response Identity"
    A->>R: "RADIUS Access-Request"
    R->>A: "RADIUS Access-Challenge with EAP method"
    A->>S: "EAP-Request method data"
    S->>A: "EAP-Response method data"
    A->>R: "RADIUS Access-Request with response"
    R->>A: "RADIUS Access-Accept with VLAN and ACL"
    A->>S: "EAP-Success"
    A->>A: "Port authorised, apply VLAN and ACL"
```

Important parts of the diagram: the switch does not decide identity itself; it relays to RADIUS. The Access-Accept can carry attributes that tell the switch which VLAN to assign and which filter to apply. That is where authentication becomes authorisation. A failure leaves the port unauthorised, and only EAPOL passes.

## Authentication methods and credentials

Common EAP methods include EAP-TLS (certificate-based, strong), EAP-PEAP with a password inside a TLS tunnel, and TEAP. EAP-TLS is generally preferred for managed devices because it provides mutual authentication: the server proves itself with a certificate too, which prevents a rogue server from collecting credentials. The wireless equivalents are covered in Module 4's enterprise Wi-Fi notes.

Credentials should be unique per user or device. A shared "lab" account defeats accountability because the RADIUS record cannot distinguish individuals. Certificates need a lifecycle: issuance, renewal, and revocation. An expired certificate is a common cause of sudden access failure.

## MAB and non-supplicant devices

Not every device can run an 802.1X supplicant. Printers, cameras, and some industrial devices need an alternative. MAC Authentication Bypass (MAB) uses the device's MAC address as the identity: the switch sends the MAC to RADIUS, which looks it up in an allow list.

MAB is weaker than 802.1X because a MAC address is visible and can be spoofed.[[MAC-Spoofing]] in Module 2 covers the mechanism. To reduce risk, MAB devices should be placed in a restricted VLAN with narrow ACLs, and the allow list should be tied to an asset inventory. MAB should never grant the same access as certificate-based authentication.

## Posture assessment and quarantine

NAC (Network Access Control) products extend 802.1X with posture assessment: before or after admission, the client is checked for patch level, antivirus state, disk encryption, or configuration compliance. Based on the result, the system chooses an outcome:

- Full access: compliant device, intended VLAN.
- Restricted or quarantine VLAN: non-compliant device can reach remediation servers only.
- Deny: unknown or unmanaged device gets no network access.

Quarantine is a corrective control as well as a preventive one: a device already on the network can be moved when monitoring detects suspicious behaviour. The quarantine VLAN must provide access to patch and update services, or the user cannot fix the problem. It must not provide access to internal resources.

> [!important+] Fail-open versus fail-closed
>
> If the RADIUS server is unreachable, the switch must choose: fail closed (no access, including for legitimate users) or fail open (allow access, losing the control). A critical environment may need redundant RADIUS servers and a documented failure policy. An undocumented fail-open is a security hole; an undocumented fail-closed is an outage.

## Enforcement mechanisms

The authentication decision is only useful if the switch can enforce it. Common enforcement actions are:

- Dynamic VLAN assignment: RADIUS returns a VLAN attribute; the port moves to that VLAN.
- Downloadable ACLs (dACL): RADIUS returns filter rules applied to the port.
- Static ACLs selected by identity group: the switch maps the authenticated role to a preconfigured filter.
- Session timeout and reauthentication: forces periodic reassessment.
- Port shutdown or quarantine on repeated failure.

[[Network-Segmentation]] and [[Security-Zones]] explain how the assigned VLAN fits into the zone model. [[Network-Security-Policies]] covers rule semantics.

## Minimal lab configuration and rollback

On Cisco IOS 15.x, a minimal 802.1X configuration on a lab switch (with a lab RADIUS server) looks like this:

```cisco
aaa new-model
aaa authentication dot1x default group radius
dot1x system-auth-control
!
radius server LAB-RADIUS
 address ipv4 192.168.56.50 auth-port 1812 acct-port 1813
 key Lab-Only-Password-123
!
interface GigabitEthernet0/2
 switchport mode access
 dot1x port-control auto
```

Purpose: enable AAA, make 802.1X use a RADIUS server group, enable the system, define a lab RADIUS server with a dummy shared secret, and require 802.1X on a lab access port. Privileges: privileged EXEC. Expected result: a supplicant must authenticate before the port forwards traffic. Common errors: wrong UDP ports (1812 authentication, 1813 accounting), a mismatched shared secret, and forgetting `dot1x system-auth-control`.

> [!warning+] Access-affecting configuration
>
> Enabling 802.1X can lock out every connected device, including your management host. In the lab, use a console connection, keep one port unconfigured for management, save the running configuration, and prepare the rollback: `no dot1x port-control auto` on the interface and `no dot1x system-auth-control` globally. Never apply this on a shared network.

Verification commands (read-only):

```cisco
show dot1x interface GigabitEthernet0/2 details
show aaa servers
```

These show the port's authentication state and RADIUS server reachability. Illustrative output varies by release. A port stuck in `unauthorised` usually indicates a RADIUS problem or a missing supplicant configuration.

## Failure modes and bypasses

- MAB spoofing: an attacker copies an allowed MAC address. Mitigate with narrow MAB policies and port security.
- Rogue authentication server: if the supplicant does not validate the server certificate, credentials can be harvested. Use EAP-TLS or enforce server certificate validation.
- Fail-open policy: a RADIUS outage becomes an open door. Use redundancy and document the choice.
- Posture agent bypass: an unmanaged device cannot report posture. Place it in a restricted VLAN.
- VLAN assignment abuse: a compromised RADIUS account can place any device in any VLAN. Protect the RADIUS configuration and audit changes.

## Small office and enterprise practice

Small office: 802.1X is often too much operational overhead. A practical approach uses WPA2/WPA3 on Wi-Fi with a strong unique password, disabled spare ports, port security limiting MAC counts, and a guest VLAN. A single management workstation administers the router. This provides admission control at a level the office can maintain.

Enterprise: 802.1X with EAP-TLS for managed devices, MAB with restricted access for printers and cameras, posture assessment with quarantine, dynamic VLAN assignment tied to the zone model, redundant RADIUS servers, and accounting records fed to the logging system. Remote users are treated similarly through the VPN gateway. [[Network-Monitoring]] explains how to collect the resulting evidence.

## Design versus implementation

The design states which identities may access which zones, what happens to non-compliant devices, and the failure policy. The implementation realizes it in RADIUS policies, switch configuration, and VLAN assignments. A design can require certificate-based access while the implementation leaves MAB broadly permitted; an implementation can be technically correct while the design assigns every user to the same VLAN, making the authentication pointless. [[Network-Security-Assessment]] verifies both.

## References

- "IEEE 802.1X — Standard for Port-Based Network Access Control" — IEEE Standards Association, current version. https://standards.ieee.org/. Accessed 2026-11-23.
- "Extensible Authentication Protocol (EAP)" (RFC 3748) — IETF, 2004. https://www.rfc-editor.org/rfc/rfc3748. Accessed 2026-11-23.
- "Remote Authentication Dial-In User Service (RADIUS)" (RFC 2865) — IETF, 2000. https://www.rfc-editor.org/rfc/rfc2865. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
