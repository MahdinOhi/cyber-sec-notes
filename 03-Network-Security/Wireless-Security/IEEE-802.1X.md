---
title: IEEE 802.1X
aliases:
  - Port-Based Network Access Control
  - 802.1X Protocol Mechanics
  - EAPOL Operation
tags:
  - wireless-security
  - protocol
  - 8021x
  - eapol
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# IEEE 802.1X

> [!info]+ Key idea
>
> IEEE 802.1X is a standard for port-based network access control. It keeps a connection blocked until authentication succeeds, using EAPOL (EAP over LAN) frames between the client and the network device. In Wi-Fi the "port" is the logical link between one client and one access point.

> [!note]+ Where this note fits
>
> This note explains the protocol: roles, EAPOL frames, the controlled-port model, and the authenticator state machine. [[802.1X-Deployment]] covers implementation and migration, [[EAP]] explains the authentication framework carried inside EAPOL, [[RADIUS]] explains the backend protocol, and [[Enterprise-Wi-Fi-Authentication]] follows the whole authentication transaction including certificates and policy.

## Purpose and background

IEEE 802.1X was first published in 2001 and has been revised several times, with IEEE 802.1X-2020 being the current revision referenced here. It was created for switched Ethernet, where a physical port can be held in an unauthorised state until a device proves its identity. The same model was adopted for wireless LANs through IEEE 802.11i, which is why enterprise Wi-Fi depends on it today.

The problem it solves is simple to state. A network cable or a radio link exists before anyone has authenticated. Without a control mechanism, any device that can physically connect or associate can send traffic. 802.1X adds a gate: only authentication traffic is allowed through until an authentication server says the device is acceptable.

Three terms describe the participants. They come from 802.1X and are also used, with slightly different names, in RFC 3748:

| 802.1X role | RFC 3748 term | Device in a Wi-Fi lab | Responsibility |
|---|---|---|---|
| Supplicant | Peer | Client running [[wpa_supplicant]] or an operating-system supplicant | Responds to authentication requests and supplies credentials |
| Authenticator | Authenticator | AP running [[hostapd]], or a switch | Controls the port and relays authentication messages |
| Authentication server | Backend authentication server | [[RADIUS]] server such as FreeRADIUS | Validates credentials and returns the decision and policy |

The authenticator does not need to understand the authentication method. It acts as a pass-through, encapsulating the supplicant's messages into RADIUS packets and acting on the server's answer. This separation is the main design benefit: new authentication methods can be added at the server without upgrading every AP.

## The port model

The central idea is that each connection has two logical ports, not two physical connectors:

- The uncontrolled port allows only EAPOL (EAP over LAN) frames between the supplicant and the authenticator. This is the small opening that lets authentication happen before identity is established.
- The controlled port carries all other traffic. It starts in an unauthorised state, which blocks normal data frames, and moves to an authorised state only after a successful authentication result.

On a wired switch, each physical port has its own pair of logical ports. On wireless, the "port" is per association: every associated client has its own controlled port on the AP. This is why one authenticated client does not automatically open the gate for another.

```mermaid
flowchart LR
    SUP["Supplicant"]
    UNC["Uncontrolled port<br/>EAPOL only"]
    CTRL["Controlled port<br/>normal data"]
    PAE["Authenticator PAE<br/>state machine"]
    RAD["Authentication server<br/>RADIUS"]
    NET["Protected network"]

    SUP -->|"EAPOL frames"| UNC
    UNC --> PAE
    PAE <-->|"EAP in RADIUS"| RAD
    PAE -->|"opens on success"| CTRL
    SUP --> CTRL
    CTRL --> NET
```

In the diagram, the authenticator's Port Access Entity (PAE, the protocol engine that implements 802.1X) sits between the two ports and the RADIUS server. EAPOL frames travel on the uncontrolled path; user traffic flows only after the PAE authorises the controlled port. An EAPOL-Logoff frame from the supplicant, or a link-down event, returns the port to the unauthorised state.

> [!important+] The controlled port is not encryption
>
> Authorising the controlled port permits frames to pass; it does not protect them on the air. Encryption comes from WPA2 or WPA3 key management, whose keys are derived from the authentication result ([[WPA2-Enterprise]], [[WPA3-Enterprise]]). Both controls must work together.

## EAPOL frame structure

EAPOL is defined by IEEE 802.1X, not by the IETF. It carries EAP packets (see [[EAP]]) over a local network segment using EtherType `0x888e`.

| Field | Size | Meaning |
|---|---|---|
| Version | 1 octet | Protocol version; current value is 2 (802.1X-2004 and later) |
| Packet Type | 1 octet | Identifies the EAPOL message type |
| Packet Length | 2 octets | Length of the Packet Body in octets; zero for some types |
| Packet Body | Variable | The carried EAP packet or type-specific data |

The main EAPOL packet types are:

| Type value | Name | Purpose |
|---|---|---|
| 0 | EAP-Packet | Carries a normal EAP Request, Response, Success, or Failure |
| 1 | EAPOL-Start | Supplicant asks the authenticator to begin authentication |
| 2 | EAPOL-Logoff | Supplicant asks to return the port to unauthorised |
| 3 | EAPOL-Key | Carries key-management data such as the four-way handshake |
| 4 | EAPOL-Encapsulated-ASF-Alert | Carries management alerts |

Type 3 is particularly important in wireless networks: after EAP succeeds, the four-way handshake that installs the WPA2/WPA3 encryption keys also travels in EAPOL frames ([[WPA2]]). [[Wireshark-for-Wireless]] shows how to display these with the `eapol` filter.

## Communication sequence

The exchange is lock-step: the authenticator sends one request, the supplicant answers, and the pair repeats until the server decides.

```mermaid
sequenceDiagram
    participant S as Supplicant client
    participant A as Authenticator AP
    participant R as Auth server RADIUS
    S->>A: EAPOL-Start optional
    A->>S: EAP-Request Identity
    S->>A: EAP-Response Identity
    A->>R: Access-Request with EAP-Message
    R->>A: Access-Challenge with next EAP-Request
    A->>S: EAP-Request method data
    S->>A: EAP-Response method data
    A->>R: Access-Request with EAP-Message
    R->>A: Access-Accept plus MSK and policy attributes
    A->>S: EAP-Success
    Note over A: Controlled port becomes authorised
    A->>S: EAPOL-Key four-way handshake
    S->>A: EAPOL-Key replies
    Note over S,A: Encrypted data may now flow
```

Reading the diagram: the authenticator never sees the credentials. It converts EAPOL frames into RADIUS EAP-Message attributes and back. The Access-Accept carries both the decision and the keying material (the MSK) that the AP uses for the four-way handshake. The controlled port opens at EAP-Success, but useful data is protected only after the four-way handshake completes.

## Authenticator state machine and port authorisation

IEEE 802.1X defines state machines for the authenticator PAE and for the backend authentication interaction. A simplified view of the PAE lifecycle is:

```mermaid
flowchart TD
    INIT["Initialise on link up"] --> DISC["Disconnected: port unauthorised"]
    DISC -->|"EAPOL-Start or port enabled"| CONN["Connecting"]
    CONN --> AUTH["Authenticating: relay EAP"]
    AUTH -->|"Access-Accept and EAP-Success"| AUTHD["Authenticated: port authorised"]
    AUTH -->|"Access-Reject, EAP-Failure, or timeout"| HELD["Held: temporary block"]
    HELD -->|"backoff timer expires"| CONN
    AUTHD -->|"EAPOL-Logoff or link down"| DISC
    AUTHD -->|"reauthentication timer"| CONN
    FORCEU["Force Unauthorized: administrative override"] --> DISC
    FORCEA["Force Authorized: administrative override"] --> AUTHD
```

The names above are a teaching simplification; the exact state names and transitions are specified in IEEE 802.1X-2020 and vary slightly between revisions and vendor documentation. The behaviour to remember is:

- On link up the port is unauthorised. Only EAPOL passes.
- Authentication runs through the backend server. Success authorises the port; failure holds it down for a backoff period to avoid constant retries.
- Reauthentication can be scheduled with a timer. In Wi-Fi this is usually handled by session-timeout or by the AP, and too-short timers cause noticeable interruptions.
- Administrative overrides exist (force authorised, force unauthorised). Force authorised is dangerous because it bypasses authentication entirely and should only be used in a controlled lab or for a deliberately unmanaged port.

Port authorisation is binary at this layer. More detailed policy, such as which VLAN or filter applies, is returned by the RADIUS server as attributes and applied by the authenticator ([[RADIUS]]).

## Wired and wireless use

On a wired switch, 802.1X protects each physical access port. A single device connects, authenticates, and gets access. If a hub or an unmanaged switch is attached, multiple devices may appear behind one port, which is why many networks limit the port to one MAC address or add MAC authentication bypass with strict controls.

On wireless, the AP is the authenticator for every association. Important differences are:

- There is no physical port to hold down. The AP withholds association-level data forwarding and RSN key installation instead.
- The four-way handshake follows EAP-Success and uses EAPOL-Key frames, tying the authentication result to encryption keys.
- A client can roam to another AP. Without key caching or 802.11r, the full EAP exchange repeats at each AP, which is slow; see [[Secure-Roaming]].
- Beacons and probe responses are not protected by 802.1X. A rogue AP can advertise the same SSID; this is why clients must validate the server certificate inside EAP ([[Evil-Twin-Attacks]], [[Strong-Wireless-Authentication]]).

## Attack surface, detection, and mitigation

| Threat | Mechanism | Detection | Mitigation |
|---|---|---|---|
| Rogue authenticator / evil twin | Fake AP solicits EAP and harvests credentials | WIDS alerts, unknown BSSID ([[Rogue-AP-Detection]]) | Validate server certificate; use EAP-TLS |
| EAPOL-Logoff spoofing | Attacker sends logoff to force a client offline | WIDS counts of logoff frames; client complaints | PMF where applicable; switch port controls; rate limiting |
| Identity disclosure | Outer Identity sent in the clear before the TLS tunnel | Capture shows plaintext identity | Anonymous outer identity with protected inner identity |
| EAPOL-Key flooding | Many key frames exhaust AP state | AP and WIDS counters ([[Wireless-Intrusion-Detection]]) | Firmware limits, WIDS alerting, PMF |
| Downgrade to weak method | Attacker Nak loops toward a weaker EAP type | EAP debug logs show repeated Nak | Restrict allowed methods on server and client |
| Force-authorised misconfiguration | Port left open by administrative override | Config audit ([[Wireless-Security-Auditing]]) | Prohibit overrides outside maintenance; alert on drift |

802.1X does not authenticate the AP to the client by itself. Mutual authentication comes from the EAP method, especially EAP-TLS, and from validating the server certificate chain and name. This is the most common enterprise Wi-Fi configuration error and is covered in [[EAP]] and [[Enterprise-Wi-Fi-Authentication]].

## Verification in a lab

All commands below assume your own AP and client on `192.168.56.0/24` or `10.0.0.0/24`.

1. Confirm the supplicant reached the authenticated state:

```bash
# Show the client's current authentication state
wpa_cli -i wlan0 status
```

Illustrative output:

```text
# Example output (illustrative), wpa_cli 2.11
bssid=aa:bb:cc:dd:ee:01
ssid=Lab-Enterprise
wpa_state=COMPLETED
key_mgmt=IEEE8021X
```

2. Confirm the AP sees an authorised station:

```bash
hostapd_cli -i wlan0 all_sta
```

Look for the `AUTHORIZED` flag beside the client MAC. If the station is associated but not authorised, the EAP exchange failed or is still running.

3. Capture EAPOL frames for packet-level study:

```bash
# Capture EAPOL on the managed lab interface (EtherType 0x888e)
sudo tcpdump -i wlan0 -s 0 -w /tmp/lab-eapol.pcap ether proto 0x888e
```

`-i` selects the lab interface, `-s 0` captures full frames, `-w` writes the file, and the filter restricts capture to EAPOL. In Wireshark the display filter `eapol` shows the same frames; `eapol.type` distinguishes EAPOL-Start, Logoff, and Key frames. Radio-level capture needs monitor mode ([[Wireshark-for-Wireless]]).

4. On a Cisco IOS 15.x switch used as a wired authenticator:

```cisco
show dot1x all summary
show dot1x interface GigabitEthernet0/1 details
```

Illustrative output:

```text
# Example output (illustrative), Cisco IOS 15.x
Dot1x Info for GigabitEthernet0/1
-----------------------------------
PAE                       = AUTHENTICATOR
PortControl               = AUTO
ControlDirection          = Both
HostMode                  = SINGLE_HOST
Port Status               = AUTHORIZED
```

> [!warning]+ Access-affecting commands
>
> Enabling 802.1X on a switch port or changing port control to `FORCE-UNAUTHORIZED` will disconnect connected devices. Apply changes to one lab port at a time, keep a console session open, and return the port to its previous mode with `no dot1x pae authenticator` or the saved configuration if access is lost.

Common errors include `CTRL-EVENT-EAP-FAILURE` on the client (backend rejected the credentials), a station stuck without `AUTHORIZED` on the AP (RADIUS unreachable or shared secret mismatch), and no EAPOL frames captured (wrong interface or monitor mode not active). [[802.1X-Deployment]] gives a full troubleshooting matrix.

## Failure scenarios and enterprise practice

When RADIUS is unreachable, no new client can authorise. Enterprise designs therefore use at least two servers, with the AP configured for primary and secondary. Some switches support a fallback that authorises clients when the server is unavailable; this weakens security and should be an explicit, documented decision rather than an accident.

At scale, 802.1X is one input to Network Access Control. The authentication result, device posture, and location combine to decide the VLAN, ACL, and session timeout. [[Enterprise-Wi-Fi-Security]] describes that architecture, [[Wireless-Network-Segmentation]] the resulting segments, and [[Wireless-Monitoring]] the telemetry that shows whether port authorisation is behaving normally.

## Summary

IEEE 802.1X holds a connection in an unauthorised state until authentication succeeds. The supplicant, authenticator, and authentication server exchange EAPOL frames locally and EAP inside RADIUS remotely. The uncontrolled port carries only EAPOL; the controlled port opens on success and closes on logoff, link loss, or reauthentication. Wireless uses the same model per association, with the four-way handshake installing encryption keys after EAP-Success. Verify with `wpa_cli status`, `hostapd_cli all_sta`, an EAPOL capture, and switch port status. The protocol provides access control, not mutual authentication or encryption; those come from the EAP method and WPA2/WPA3.

## References

- [IEEE 802.1X-2020: Port-Based Network Access Control](https://standards.ieee.org/ieee/802.1X/7060/) — IEEE, 2020. Accessed 2026-11-24.
- [RFC 3748: Extensible Authentication Protocol (EAP)](https://www.rfc-editor.org/rfc/rfc3748) — IETF, June 2004. Accessed 2026-11-24.
- [RFC 3579: RADIUS Support for Extensible Authentication Protocol (EAP)](https://www.rfc-editor.org/rfc/rfc3579) — IETF, September 2003. Accessed 2026-11-24.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current (802.11-2020). Accessed 2026-11-24.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-24.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-24.
