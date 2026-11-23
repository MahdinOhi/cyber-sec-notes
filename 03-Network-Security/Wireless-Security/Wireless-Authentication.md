---
title: Wireless Authentication
aliases:
  - WLAN Authentication
  - Wi-Fi Authentication Overview
tags:
  - network-security
  - wireless
  - authentication
  - 80211
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Authentication

> [!info]+ Key idea
>
> Wireless authentication answers the question "who is allowed onto this network?" It happens at two different levels: 802.11 link authentication, which is mostly a formality, and real authentication through a pre-shared key, SAE, or 802.1X/EAP. Confusing the two is a common source of insecure configuration.

---

## 1. Two meanings of authentication in Wi-Fi

The word authentication is used for two distinct exchanges in 802.11.

- 802.11 link authentication: the exchange of Authentication management frames that moves a station from State 1 to State 2 in the 802.11 state machine. With Open System authentication this exchange proves nothing; it is two frames saying "authenticate me" and "ok". With Shared Key authentication it uses WEP and is obsolete and insecure.
- Security authentication: the exchange that proves knowledge of a credential and establishes keys. In personal mode this is the PSK-based 4-Way Handshake or SAE. In enterprise mode it is 802.1X with EAP. This is the authentication that matters.

A client can complete 802.11 authentication and association on an open network without proving any identity. On a secured network, the real authentication happens after association, during key establishment.

> [!important]+ Open System authentication is not authentication
>
> Open System authentication does not verify who the client is. It exists so that the 802.11 state machine has a defined step. Do not read "Authentication: Open" in a tool output as meaning the network is insecure by itself; look at the key management suite to see what actually protects the network.

---

## 2. The main authentication methods

Wireless networks use several authentication approaches, from weakest to strongest.

| Method | Credential | Mutual authentication | Offline dictionary resistance | Typical use |
|---|---|---|---|---|
| Open (no security) | None | No | Not applicable | Public hotspots; use OWE instead |
| WEP Shared Key | WEP key | Weak | No | Obsolete |
| WPA/WPA2-Personal (PSK) | Passphrase | Yes, via 4-Way Handshake | No | Homes, small offices |
| WPA3-Personal (SAE) | Password | Yes, via SAE | Yes | Modern personal networks |
| WPA2/WPA3-Enterprise | User or machine credentials via EAP | Yes, with certificates | Depends on EAP method | Enterprises |
| OWE | None (ephemeral DH) | No | Not applicable | Open networks needing encryption |
| Captive portal | Web login after association | No link-layer proof | Not applicable | Hotspots, guest networks |

Captive portals deserve a note: they authenticate a user at the application layer after the client already has network access to the portal. They do not protect the radio link, and they are vulnerable to evil twin attacks unless combined with a secure transport such as HTTPS with a trusted certificate.

---

## 3. PSK authentication and its weakness

In WPA2-Personal, the passphrase is converted into a 256-bit Pairwise Master Key (PMK) using PBKDF2-HMAC-SHA1 with the SSID as the salt and 4096 iterations. Both the client and AP know this PMK. The 4-Way Handshake then proves that each side knows the PMK and derives the traffic keys.

The critical weakness is that the handshake is observable. An attacker who captures a client's handshake obtains the ANonce, SNonce, and both MAC addresses. They can then guess a password, derive a candidate PMK, compute a candidate PTK, and check the MIC in message 2 of the handshake. This check can be done offline, at high speed, with no further interaction with the network. A weak passphrase can be recovered in minutes or hours using GPU hardware. See [[WPA2-Personal]] and [[Wireless-Password-Attacks]].

Mitigations:

- Use a long random passphrase (at least 20 characters from a large alphabet).
- Use WPA3-Personal, whose SAE handshake prevents passive capture from being used for offline guessing.
- Enable PMF to force an attacker to do an active attack rather than a passive deauthentication-and-recapture attack.

---

## 4. SAE authentication

WPA3-Personal replaces the PSK exchange with SAE (Simultaneous Authentication of Equals), specified in IEEE 802.11 and based on the Dragonfly key exchange (RFC 7664). SAE uses a password element derived from the password and SSID, plus ephemeral keys, so that each authentication produces fresh session keys.

The SAE exchange has two phases:

- Commit: each side sends a scalar and an elliptic-curve element derived from a fresh random value and the password element.
- Confirm: each side sends a hash that proves it derived the same key.

An attacker who passively observes this exchange learns nothing that can be tested against a password guess, because the ephemeral values differ each time. To guess a password, the attacker must actively interact with a participant, which is detectable and rate-limitable. SAE also provides forward secrecy: compromising the password later does not reveal past session keys. See [[WPA3-Personal]].

---

## 5. Enterprise 802.1X authentication

Enterprise networks use IEEE 802.1X, which defines three roles:

- Supplicant: the client that wants access.
- Authenticator: the AP that controls the port.
- Authentication server: usually a RADIUS server that validates credentials.

The supplicant and authenticator exchange EAP frames encapsulated in EAPOL (EAP over LAN). The authenticator encapsulates those frames in RADIUS and sends them to the server. Only after the server sends Access-Accept does the AP allow the client to pass traffic and begin the 4-Way Handshake using the PMK derived from the EAP method's MSK.

The EAP method determines the credential and security properties:

- EAP-TLS uses client and server certificates and provides strong mutual authentication.
- PEAP and EAP-TTLS create a TLS tunnel and then authenticate the user inside it, commonly with a username and password.
- EAP-MD5, EAP-OTP, and EAP-GTC are non-compliant with wireless requirements because they lack key derivation and mutual authentication, as stated in RFC 4017.

See [[IEEE-802.1X]], [[EAP]], [[RADIUS]], and [[Enterprise-Wi-Fi-Authentication]].

---

## 6. OWE: encryption without authentication

OWE (Opportunistic Wireless Encryption, RFC 8110) performs an unauthenticated Diffie-Hellman exchange during association. The resulting shared secret becomes the PMK for the ordinary 4-Way Handshake. This gives encryption without requiring a password.

OWE protects against passive eavesdropping but not against an active attacker who impersonates an AP, because there is no authentication of either side. It is a replacement for an open network or a public shared PSK, not for a real authentication protocol. See [[OWE]].

---

## 7. Authentication and key management suites

The RSN information element in beacons advertises the Authentication and Key Management (AKM) suite. Common AKM selectors include:

- `00-0F-AC:1` — 802.1X (enterprise)
- `00-0F-AC:2` — PSK (WPA2-Personal)
- `00-0F-AC:8` — SAE (WPA3-Personal)
- `00-0F-AC:18` — OWE
- `00-0F-AC:12` — SUITE-B-192 (WPA3-Enterprise 192-bit mode)

A client selects an AP partly by matching these selectors, so the AKM in the beacon determines which authentication method will run. Checking the AKM is the most reliable way to find out what a network actually uses.

---

## 8. Verifying authentication in a lab

```bash
# Purpose: show the AKM suite and ciphers your own AP advertises
iw dev wlan0 scan | grep -A 12 'SSID: Lab-AP'

# Purpose: show which key management and cipher your client negotiated
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|group_cipher|wpa_state'

# Purpose: start a client with debug output to watch the authentication exchange
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211 -d
```

In the scan output, an `RSN:` line lists `* Authentication suites: PSK`, `SAE`, or `IEEE8021X`, and a `* Pairwise ciphers: CCMP` line. After a successful connection, `wpa_cli status` shows the negotiated `key_mgmt`, for example `WPA2-PSK`, `SAE`, or `WPA-EAP`. Debug output from `wpa_supplicant` shows the sequence of EAPOL frames and confirms which handshake ran.

In Wireshark, filter a capture of your own AP with:

```text
eapol                       # all EAPOL frames, including the 4-Way Handshake
wlan.fc.type_subtype==0x0b  # 802.11 Authentication management frames
```

---

## 9. Common mistakes

- Treating Open System authentication as a security control.
- Allowing WPA and WPA2 mixed mode, letting an attacker negotiate TKIP.
- Using a short or dictionary-based PSK with WPA2.
- Connecting to enterprise networks with server certificate validation disabled.
- Assuming captive portal login protects the radio link.
- Forgetting that authentication and association are separate steps; a client can be associated but not yet authorized to pass traffic.

---

## 10. Summary

Wi-Fi authentication has two layers: the largely ceremonial 802.11 Authentication frame exchange and the real authentication that establishes keys. The main real methods are PSK with the 4-Way Handshake, SAE with its offline-dictionary resistance, 802.1X with EAP and RADIUS for enterprise, and OWE for unauthenticated encryption. The AKM suite in the RSN element tells you which one a network uses.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [RFC 4017: EAP Method Requirements for Wireless LANs](https://www.rfc-editor.org/rfc/rfc4017) — D. Stanley, J. Walker, B. Aboba, IETF, March 2005. Accessed 2026-11-23.
- [RFC 5247: EAP Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — B. Aboba, D. Simon, P. Eronen, IETF, August 2008. Accessed 2026-11-23.
- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110) — D. Harkins and W. Kumari, IETF, March 2017. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
