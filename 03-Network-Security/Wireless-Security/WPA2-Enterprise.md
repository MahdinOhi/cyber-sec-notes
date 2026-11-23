---
title: WPA2-Enterprise
aliases:
  - WPA2-802.1X
  - Enterprise Wi-Fi WPA2
tags:
  - network-security
  - wireless
  - authentication
  - enterprise
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA2-Enterprise

> [!info]+ Key idea
>
> WPA2-Enterprise replaces the shared passphrase with per-user or per-device authentication through 802.1X, EAP, and a RADIUS server. Each user has their own credentials, access can be revoked centrally, and the EAP method produces keying material for the 4-Way Handshake.

---

## 1. Why enterprise mode exists

WPA2-Personal has a structural problem: everyone shares one passphrase. In an organisation this means no individual accountability, no per-user revocation, and a credential that spreads as people leave. WPA2-Enterprise solves this by using the IEEE 802.1X port-based access control framework.

In enterprise mode:

- Each user or device authenticates with its own credentials.
- A central RADIUS server validates the credentials and returns an authorisation decision.
- The EAP method derives keying material, from which the PMK is taken.
- The AP acts as an authenticator that enforces the decision.

The result is that revoking one user does not affect anyone else, and logs identify who connected.

---

## 2. Architecture and roles

Three roles are defined by 802.1X:

- Supplicant: the client software that wants network access.
- Authenticator: the AP that controls the port and relays EAP messages.
- Authentication server: typically a RADIUS server that validates credentials.

The AP has two logical ports: an uncontrolled port that only carries EAPOL frames, and a controlled port that carries all other traffic. Before authentication succeeds, the controlled port is blocked. After success, it opens. This is why a client can exchange authentication frames but cannot reach the network before credentials are validated.

```mermaid
flowchart LR
    S["Supplicant - client"] -->|"EAPOL over 802.11"| A["Authenticator - AP"]
    A -->|"EAP in RADIUS Access-Request over UDP"| R["RADIUS server"]
    R -->|"Access-Accept or Access-Reject"| A
    R --> U["Identity store - LDAP or AD"]
    R --> C["Certificate authority / PKI"]
    A --> D["Controlled port to LAN"]
```

The diagram shows the trust boundaries. The client talks to the AP over EAPOL; the AP talks to the RADIUS server over RADIUS; the RADIUS server consults an identity store and a PKI. See [[IEEE-802.1X]], [[EAP]], and [[RADIUS]].

---

## 3. Complete authentication flow

This is the full WPA2-Enterprise sequence, from association to data transfer.

```mermaid
sequenceDiagram
    participant S as Supplicant
    participant AP as Authenticator (AP)
    participant R as RADIUS server
    S->>AP: 802.11 Authentication and Association
    AP->>S: EAP-Request/Identity
    S->>AP: EAP-Response/Identity
    AP->>R: RADIUS Access-Request (EAP-Message)
    R->>AP: RADIUS Access-Challenge (EAP method begins)
    AP->>S: EAP-Request (method-specific)
    S->>AP: EAP-Response (credentials proof)
    AP->>R: RADIUS Access-Request (EAP-Message)
    Note over S,R: EAPMethod runs, TEKs protect inner exchange
    R->>AP: RADIUS Access-Accept + MSK
    AP->>S: EAP-Success
    Note over AP: PMK = first 256 bits of MSK
    AP->>S: 4-Way Handshake Msg 1 (ANonce)
    S->>AP: Msg 2 (SNonce, MIC)
    AP->>S: Msg 3 (GTK, MIC, Install)
    S->>AP: Msg 4 (MIC)
    Note over AP: controlled port authorized, data flows
```

The flow has three phases, matching the EAP keying framework in RFC 5247:

1. Discovery and association: the client finds the AP and associates.
2. Authentication: EAP runs between supplicant and RADIUS server, relayed by the AP. On success, the server sends the MSK to the AP in the Access-Accept.
3. Secure association: the 4-Way Handshake derives the PTK and GTK, then the controlled port opens.

### Key derivation

The EAP method exports a Master Session Key (MSK) of at least 64 octets. In 802.11, the first 256 bits of the MSK become the PMK. From there, the process is identical to WPA2-Personal:

```text
PMK  = MSK[0..31]                         (first 32 octets)
PTK  = PRF-384(PMK, "Pairwise key expansion", ...nonces and MACs...)
KCK, KEK, TK = split(PTK)
GTK  = derived by AP from GMK and GNonce
```

The critical difference is that the PMK is fresh for each authentication and is never derived from a shared password. With EAP-TLS, it is derived from a fresh TLS session with ephemeral keys, which gives forward secrecy.

---

## 4. EAP methods suitable for enterprise Wi-Fi

RFC 4017 defines requirements for EAP methods used in wireless LANs: key derivation of at least 128 bits, mutual authentication, dictionary attack resistance, and protection against man-in-the-middle attacks. Methods that fail these requirements include EAP-MD5, EAP-OTP, and EAP-GTC.

Common compliant methods:

| Method | Credential | Strength | Notes |
|---|---|---|---|
| EAP-TLS | Client and server certificates | Very strong | No passwords; requires PKI and certificate lifecycle |
| PEAP | Inner method, often MSCHAPv2, inside TLS tunnel | Strong if server cert validated | Widely deployed; server validation is essential |
| EAP-TTLS | Inner credentials inside TLS tunnel | Strong if server cert validated | Common in eduroam-style networks |
| EAP-SIM / EAP-AKA | SIM credentials | Strong | Mobile network operator Wi-Fi |

EAP-TLS is the strongest because it uses certificates on both sides and provides mutual authentication and forward secrecy. PEAP and EAP-TTLS are easier to deploy because they use passwords, but they require the client to validate the RADIUS server's certificate. If validation is disabled, an attacker with a fake AP and fake RADIUS server can capture credentials. See [[EAP]].

---

## 5. RADIUS involvement

The AP encapsulates EAP messages inside RADIUS packets:

- Access-Request: the AP forwards the client's EAP response, along with attributes such as NAS-Identifier, Calling-Station-Id (client MAC), and Called-Station-Id (AP MAC plus SSID).
- Access-Challenge: the server returns the next EAP message in the method.
- Access-Accept: success, carrying the MSK and any authorisation attributes such as VLAN assignment or session timeout.
- Access-Reject: failure.

RADIUS uses UDP port 1812 for authentication and 1813 for accounting. The AP and server share a secret used to authenticate packets and hide attributes such as User-Password. RADSEC (RADIUS over TLS, RFC 6614) provides confidentiality and integrity for the RADIUS connection itself. See [[RADIUS]].

> [!important]+ The RADIUS shared secret is not the user password
>
> The shared secret protects the AP-to-server channel. It is configured once on the AP and server. User credentials are separate and are checked by the server against the identity store.

---

## 6. Lab configuration

A hostapd configuration that delegates authentication to a RADIUS server:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-Enterprise
hw_mode=g
channel=6
ieee80211w=2
wpa=2
wpa_key_mgmt=WPA-EAP
auth_server_addr=10.0.0.10
auth_server_port=1812
auth_server_shared_secret=Lab-Only-RADIUS-Secret-123
rsn_pairwise=CCMP
```

Explanation:

- `wpa_key_mgmt=WPA-EAP` selects 802.1X key management.
- `auth_server_addr` points to your lab RADIUS server on the private `10.0.0.0/24` range.
- `auth_server_shared_secret` is a dummy lab-only secret.
- `ieee80211w=2` requires PMF.

A minimal FreeRADIUS configuration to accept a test user with PEAP would define `labuser` with password `Lab-Only-Password-123` in the users file and enable the `eap` module with a server certificate. This is illustrative; the exact files depend on the FreeRADIUS version. Start the server in debug mode:

```bash
# Purpose: run FreeRADIUS in the foreground with full debugging (lab server only)
sudo radiusd -X
```

`radiusd -X` prints every packet and every module decision. It is the primary troubleshooting tool. Look for `Received Access-Request`, the EAP method progress, and the final `Access-Accept` or `Access-Reject` with the MSK in the reply.

On the client, a PEAP configuration in `wpa_supplicant.conf`:

```ini
network={
    ssid="Lab-Enterprise"
    key_mgmt=IEEE8021X
    eap=PEAP
    identity="labuser"
    password="Lab-Only-Password-123"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    phase2="auth=MSCHAPV2"
}
```

The `ca_cert` line is mandatory in a real deployment: without it, the client will not validate the RADIUS server's certificate and is vulnerable to credential theft.

Verification:

```bash
# Confirm the negotiated suite on the client
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'

# Watch AP events including EAP success and port authorisation
sudo hostapd_cli all_sta
```

Expected `key_mgmt=IEEE8021X` and `wpa_state=COMPLETED`. In `radiusd -X` output, confirm that the Access-Accept contains the keying material and that the correct VLAN or filter attributes were returned.

---

## 7. Security properties and limitations

Benefits over WPA2-Personal:

- Per-user or per-device credentials with central revocation.
- Strong mutual authentication when EAP-TLS or validated PEAP is used.
- Fresh PMK per session, with forward secrecy for EAP-TLS.
- Accounting and audit trails.
- Dynamic VLAN assignment and policy enforcement.

Limitations:

- Complexity: a PKI and RADIUS infrastructure must be designed, monitored, and maintained.
- Client misconfiguration: disabled server certificate validation defeats PEAP and TTLS.
- Availability: if RADIUS is down, new clients cannot connect. Redundant servers are required.
- Legacy EAP methods such as EAP-MD5 must be prohibited.
- Supplicant differences cause interoperability problems across operating systems.

---

## 8. Summary

WPA2-Enterprise uses 802.1X with EAP and RADIUS to authenticate each user or device individually. The EAP method exports an MSK, whose first 256 bits become the PMK for the same 4-Way Handshake used in Personal mode. EAP-TLS with certificates is the strongest option; PEAP and EAP-TTLS require strict server certificate validation. Central authentication enables revocation, accounting, and policy, at the cost of operational complexity.

---

## References

- [IEEE Std 802.1X-2020: Port-Based Network Access Control](https://standards.ieee.org/ieee/802.1X/7079/) — IEEE, 2020. Accessed 2026-11-23.
- [RFC 4017: EAP Method Requirements for Wireless LANs](https://www.rfc-editor.org/rfc/rfc4017) — D. Stanley, J. Walker, B. Aboba, IETF, March 2005. Accessed 2026-11-23.
- [RFC 5247: EAP Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — B. Aboba, D. Simon, P. Eronen, IETF, August 2008. Accessed 2026-11-23.
- [RFC 2865: Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865) — C. Rigney et al., IETF, June 2000. Accessed 2026-11-23.
- [RFC 3579: RADIUS Support for EAP](https://www.rfc-editor.org/rfc/rfc3579) — B. Aboba, P. Calhoun, IETF, September 2003. Accessed 2026-11-23.
- [FreeRADIUS documentation](https://freeradius.org/documentation/) — FreeRADIUS Project, current. Accessed 2026-11-23.
