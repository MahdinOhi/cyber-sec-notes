---
title: WPA3-Enterprise
aliases:
  - WPA3 802.1X
  - WPA3 Enterprise 192-bit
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

# WPA3-Enterprise

> [!info]+ Key idea
>
> WPA3-Enterprise keeps the 802.1X/EAP architecture of WPA2-Enterprise but raises the cryptographic baseline. Its optional 192-bit mode defines a single strong suite: EAP-TLS with P-384 certificates, AES-256-GCM in TLS, GCMP-256 for data, and HMAC-SHA384 for key derivation.

---

## 1. Overview

WPA3-Enterprise is the Wi-Fi Alliance's certification for enterprise-grade WPA3. It uses 802.1X for port access control and EAP for authentication, with a RADIUS server validating credentials. The main changes from WPA2-Enterprise are:

- PMF is mandatory.
- Legacy cipher suites and EAP methods are prohibited.
- A 192-bit security mode is defined for high-assurance environments.
- Server certificate validation by clients is expected, not optional.

There are two profiles:

- WPA3-Enterprise: the standard profile, requiring modern 802.1X and PMF but allowing a range of EAP methods.
- WPA3-Enterprise in 192-bit mode: a stricter profile with a fixed set of algorithms targeting approximately 192 bits of security strength.

---

## 2. The 192-bit mode

The Wi-Fi Alliance defines the 192-bit mode as a matched set of algorithms, so no single weak component lowers the overall strength.

| Function | Algorithm | Why |
|---|---|---|
| EAP method | EAP-TLS with ECDSA P-384 | Certificate-based mutual authentication at ~192-bit strength |
| TLS | TLS 1.2 (or later) with TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 | Ephemeral key exchange, AES-256-GCM, SHA-384 |
| Data confidentiality | GCMP-256 | AES-GCM with a 256-bit key |
| Key derivation and MIC | HMAC-SHA384 | Matches the 192-bit strength target |
| Management frames | PMF mandatory, using the negotiated strong suite | Prevents forgery of deauthentication and related frames |

This mode is designed for government, defence, and regulated industries. It requires hardware and client operating systems that support GCMP-256 and the relevant TLS cipher suite, which limits compatibility.

> [!note]+ 192-bit is a security strength, not a key length
>
> The label refers to the estimated difficulty of attacking the system, measured in bits. It is achieved by combining 384-bit elliptic curves, 256-bit symmetric keys, and SHA-384. Using only a 256-bit cipher with weak authentication would not meet the profile.

---

## 3. Certificate requirements

EAP-TLS is the defining method of the 192-bit mode. Both the RADIUS server and every client need a certificate.

Server certificate:

- Issued by a CA trusted by all clients.
- Contains the Server Authentication Extended Key Usage (EKU).
- Includes a Subject Alternative Name (SAN) matching the identity clients are configured to expect.
- Has a validity period appropriate to the organisation's PKI policy.

Client certificate:

- Issued by a CA trusted by the RADIUS server.
- Contains the Client Authentication EKU.
- Includes an identity (subject or SAN) that maps to an authorisation policy, such as a user or machine account.
- Private key stored in the OS certificate store or a hardware token such as a TPM or smart card.

CA and trust:

- Clients must trust the CA that issued the server certificate. Without this, server validation fails or, worse, is disabled.
- The RADIUS server must trust the CA that issued client certificates and check revocation (CRL or OCSP).
- Certificate lifecycle (issuance, renewal, revocation) must be automated where possible; manual management of thousands of client certificates is error-prone.

See [[Certificate-Based-Authentication]] in the secure protocols module of the learning plan, and [[Enterprise-Wi-Fi-Authentication]] for lifecycle and onboarding.

---

## 4. EAP-TLS authentication flow

```mermaid
sequenceDiagram
    participant S as Supplicant with client certificate
    participant AP as Authenticator (AP)
    participant R as RADIUS server with server certificate
    S->>AP: 802.11 Authentication and Association
    AP->>S: EAP-Request/Identity
    S->>AP: EAP-Response/Identity
    AP->>R: RADIUS Access-Request (EAP Identity)
    R->>AP: EAP-Request/TLS Start
    AP->>S: EAP-Request/TLS Start
    Note over S,R: TLS handshake runs inside EAP
    S->>R: ClientHello with supported cipher suites
    R->>S: ServerHello, server certificate, CertificateRequest
    Note over S: validate server cert against trusted CA and expected name
    S->>R: client certificate, CertificateVerify with private key
    Note over R: validate client cert, EKU, revocation, identity
    R->>S: TLS Finished
    S->>R: TLS Finished
    Note over S,R: TLS session established, MSK/EMSK derived
    R->>AP: RADIUS Access-Accept with MSK
    AP->>S: EAP-Success
    AP->>S: 4-Way Handshake (ANonce, SNonce, MIC, GTK)
    Note over AP: controlled port authorized
```

Key points:

- The TLS handshake runs inside EAP, which is why EAP-TLS is sometimes called a "tunnel" method, although it is really a direct TLS session carrying authentication.
- The client validates the server certificate before sending its own. This is the step that prevents evil-twin RADIUS servers.
- The server validates the client certificate, including its EKU and revocation status.
- Both sides derive the MSK from the TLS session. The first 256 bits become the 802.11 PMK.
- Because TLS uses ephemeral key exchange, the PMK is fresh and provides forward secrecy.

---

## 5. Configuration in a lab

A hostapd configuration for WPA3-Enterprise 192-bit mode (support depends on build and hardware):

```ini
interface=wlan0
driver=nl80211
ssid=Lab-WPA3-Ent
hw_mode=a
channel=36
country_code=US
ieee80211w=2
wpa=2
wpa_key_mgmt=WPA-EAP-SUITE-B-192
rsn_pairwise=GCMP-256
group_mgmt_cipher=AES-128-CMAC
auth_server_addr=10.0.0.10
auth_server_port=1812
auth_server_shared_secret=Lab-Only-RADIUS-Secret-123
```

The `WPA-EAP-SUITE-B-192` key management selector and `GCMP-256` pairwise cipher identify the 192-bit profile. For ordinary WPA3-Enterprise without the 192-bit mode, use `wpa_key_mgmt=WPA-EAP` with `rsn_pairwise=CCMP` or GCMP depending on hardware.

On the FreeRADIUS side, enable EAP-TLS with the server certificate and CA:

```text
# Illustrative: relevant lines in the FreeRADIUS eap configuration
eap {
    default_eap_type = tls
    tls {
        private_key_file = /etc/freeradius/certs/lab-server.key
        certificate_file = /etc/freeradius/certs/lab-server.pem
        ca_file = /etc/freeradius/certs/lab-ca.pem
        ca_path = /etc/ssl/certs
    }
}
```

Start in debug mode and watch the TLS negotiation:

```bash
# Purpose: run FreeRADIUS in foreground debug mode on your lab server
sudo radiusd -X
```

A wpa_supplicant client with EAP-TLS:

```ini
network={
    ssid="Lab-WPA3-Ent"
    key_mgmt=IEEE8021X
    eap=TLS
    identity="labuser"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    client_cert="/etc/ssl/certs/lab-client.pem"
    private_key="/etc/ssl/private/lab-client.key"
}
```

The `ca_cert` line validates the server; `client_cert` and `private_key` prove the client's identity.

Verification:

```bash
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'
```

Look for a completed state and the expected cipher, for example GCMP. In `radiusd -X` output, confirm that TLS negotiated the expected cipher suite and that the Access-Accept carries the MSK.

---

## 6. Security properties and limitations

Strengths:

- Strong mutual authentication with certificates.
- No shared passwords to guess or phish.
- Forward secrecy from TLS ephemeral keys.
- High security strength in the 192-bit profile.
- Mandatory PMF.
- Central revocation through certificate revocation lists or OCSP.

Limitations:

- Requires a mature PKI and certificate lifecycle management.
- Client support for GCMP-256 and P-384 is not universal.
- EAP-TLS inner identity privacy depends on whether the outer identity is generic; some implementations leak the client certificate contents.
- RADIUS to server must itself be protected; use RADSEC (RFC 6614) where the link crosses untrusted networks.
- Misissued client certificates or a compromised CA undermines the whole system.

---

## 7. Summary

WPA3-Enterprise keeps 802.1X and EAP but raises the baseline with mandatory PMF and the 192-bit profile. That profile combines EAP-TLS with P-384 certificates, AES-256-GCM in TLS, GCMP-256, and HMAC-SHA384. Both sides need certificates, and the client must validate the server certificate against a trusted CA. The EAP-TLS exchange establishes a TLS session inside EAP, exports the MSK, and leads into the 4-Way Handshake. Strong security comes with the operational cost of running a PKI.

---

## References

- [Wi-Fi Alliance: Wi-Fi Protected Access 3](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [RFC 5216: The EAP-TLS Authentication Protocol](https://www.rfc-editor.org/rfc/rfc5216) — D. Simon, B. Aboba, R. Hurst, IETF, March 2008. Accessed 2026-11-23.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, May 2008. Accessed 2026-11-23.
- [RFC 6614: RADIUS over TLS (RadSec)](https://www.rfc-editor.org/rfc/rfc6614) — S. Winter et al., IETF, April 2012. Accessed 2026-11-23.
- [IEEE Std 802.1X-2020: Port-Based Network Access Control](https://standards.ieee.org/ieee/802.1X/7079/) — IEEE, 2020. Accessed 2026-11-23.
