---
title: WPA3
aliases:
  - Wi-Fi Protected Access 3
  - WPA3 Security
tags:
  - network-security
  - wireless
  - cryptography
  - rsn
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA3

> [!info]+ Key idea
>
> WPA3 is the current Wi-Fi security certification. It replaces the PSK handshake with SAE, which resists offline dictionary attacks and provides forward secrecy, requires PMF, and adds a 192-bit enterprise mode. Enhanced Open (OWE) brings encryption to otherwise open networks.

---

## 1. Introduction and status

The Wi-Fi Alliance announced WPA3 in January 2018 and began certification in June 2018. It was created to address the known weaknesses of WPA2, especially offline password guessing against captured 4-Way Handshakes and the lack of protection for management frames.

WPA3 is not a single protocol. It is a family of modes:

- WPA3-Personal: uses SAE (Simultaneous Authentication of Equals) instead of a PSK handshake.
- WPA3-Enterprise: uses 802.1X/EAP with stronger requirements, including an optional 192-bit security mode.
- WPA3-Enhanced Open: uses OWE (Opportunistic Wireless Encryption) to encrypt open networks without a password.

All WPA3 modes require PMF (Protected Management Frames). That single requirement eliminates a large class of deauthentication and disassociation attacks.

> [!note]+ WPA3 does not replace every WPA2 device
>
> WPA3-Personal and WPA2-Personal use different key management suites (SAE versus PSK). A WPA3 network in transition mode can accept both, but that reintroduces the weaker handshake. Prefer a separate SSID for legacy clients and retire it when possible.

---

## 2. What WPA3 fixes

| WPA2 weakness | WPA3 response |
|---|---|
| Offline dictionary attack on captured handshake | SAE: passive observation gives no password-checking oracle |
| No forward secrecy in personal mode | SAE uses ephemeral keys, so past sessions stay secret |
| PMF optional | PMF mandatory |
| Weak passwords remain common | SAE also adds resistance to weak passwords through rate-limited online guessing |
| Open networks unencrypted | Enhanced Open (OWE) encrypts without authentication |
| Enterprise mode lacks a uniform high-security profile | 192-bit mode defines a consistent strong suite |

---

## 3. SAE: the core of WPA3-Personal

SAE is a password-authenticated key exchange based on the Dragonfly protocol (RFC 7664). Both parties prove knowledge of the same password without sending anything that lets a passive observer test guesses.

### Password element derivation

Both sides derive a Password Element (PWE) from the password and the SSID by hashing and iterating a candidate into a mathematical group. WPA3 uses elliptic curve groups by default, notably group 19 (256-bit curve), group 20 (384-bit), and group 21 (521-bit). Finite-field groups are also defined.

The PWE is a point on the curve (or an element of the field) that both sides can compute independently from the password and SSID. An observer cannot easily derive it without the password.

### The SAE exchange

SAE has two phases, each with one message in each direction.

```mermaid
sequenceDiagram
    participant STA as Supplicant (client)
    participant AP as Authenticator (AP)
    Note over STA,AP: both derive PWE from password + SSID
    STA->>AP: Commit: scalar + element from fresh random value
    AP->>STA: Commit: scalar + element from fresh random value
    Note over STA,AP: each computes shared secret from own scalar + peer element
    STA->>AP: Confirm: hash token over shared secret and commit messages
    AP->>STA: Confirm: hash token
    Note over STA,AP: verify tokens, derive PMK from shared secret
    AP->>STA: 4-Way Handshake message 1 (ANonce)
    Note over STA,AP: PTK derived, GTK distributed, keys installed
```

Commit phase: each side picks a fresh random scalar and masks it using the PWE, then sends the resulting scalar and element. Because the masking depends on the PWE, an attacker cannot tell which candidate password is correct from the values alone.

Confirm phase: each side computes a hash over the shared secret and both commit messages and sends the result. If both tokens match, both sides know they derived the same secret and therefore used the same password.

After SAE succeeds, both sides derive a PMK from the shared secret. The ordinary 4-Way Handshake then runs, using EAPOL-Key descriptor version 3 with GCMP-256 or CCMP-256 depending on the negotiated suite. See [[WPA3-Personal]] for full detail.

### Why offline guessing fails

In WPA2-Personal, a captured handshake contains everything needed to test a password guess locally: nonces, MAC addresses, and a MIC. In SAE, the commit values are masked by fresh randomness. To test a guess, an attacker must send a commit and observe whether the peer's confirm succeeds. That is an online guess, which can be detected and rate-limited. Passive capture gives no answer.

### Forward secrecy

Because SAE uses fresh random scalars for every exchange, the resulting PMK and PTK are unique to that session. Stealing the password later does not reveal old session keys. This is forward secrecy, and it is a significant improvement over WPA2-Personal.

---

## 4. WPA3-Enterprise and the 192-bit mode

WPA3-Enterprise builds on WPA2-Enterprise with 802.1X/EAP and stronger requirements. The Wi-Fi Alliance defines a 192-bit security mode with a specific set of algorithms:

- EAP-TLS with ECDSA using the P-384 curve (or equivalent strong certificate-based method).
- TLS with a cipher suite providing 256-bit AES-GCM and SHA-384.
- GCMP-256 for data confidentiality.
- HMAC-SHA384 for key derivation and integrity in the 4-Way Handshake.
- A minimum of 192 bits of security strength across the whole path.

This mode is aimed at government and high-security environments. It requires a properly managed PKI: server certificates, client certificates, and a trusted CA. See [[WPA3-Enterprise]] and the EAP-TLS discussions in [[EAP]].

The ordinary WPA3-Enterprise mode does not require all of these algorithms, but still requires PMF and prohibits legacy methods such as WPA-TKIP and EAP-MD5.

---

## 5. Enhanced Open (OWE)

WPA3-Enhanced Open is the Wi-Fi Alliance name for OWE, standardised as RFC 8110. It provides encrypted wireless access without a password or any authentication.

OWE performs an unauthenticated Diffie-Hellman exchange during association. The client includes its public key in the association request and the AP includes its public key in the association response. Both sides derive a PMK from the shared secret using HKDF, then run the normal 4-Way Handshake.

The result:

- Passive eavesdropping is prevented, because frames are encrypted.
- Authentication is absent, so an active attacker can impersonate an AP and relay traffic. OWE does not stop evil twins.
- Users see an open network (no lock icon), which is intentional: OWE is not a claim of identity.

OWE is a replacement for open networks and for public shared PSKs printed on cafe walls. It is not a replacement for 802.1X. See [[OWE]].

---

## 6. Transition modes and compatibility

A WPA3 network can be configured in transition mode, where both SAE and PSK are accepted on the same SSID. This lets old clients connect with WPA2 while new clients use SAE. The cost is that an attacker can force a WPA3-capable client down to PSK by impersonating an AP that only offers PSK, if the client is permissive.

Current guidance:

- If all clients support WPA3, disable transition mode and use SAE only.
- If legacy clients must be supported, put them on a separate SSID and VLAN, and keep WPA3 pure on the main SSID.
- Require PMF in all modes.
- Disable WPS entirely.

---

## 7. Lab configuration

A WPA3-Personal lab AP with hostapd:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-WPA3
hw_mode=a
channel=36
country_code=US
ieee80211w=2
wpa=2
wpa_key_mgmt=SAE
sae_password=Lab-Only-Password-123
rsn_pairwise=CCMP
```

The `SAE` key management selector is what makes this WPA3 despite `wpa=2` in hostapd's configuration syntax. `ieee80211w=2` makes PMF mandatory. Some builds also support `sae_group=19` to select the elliptic curve group. Check your hostapd version's documentation.

Client configuration in `wpa_supplicant`:

```ini
network={
    ssid="Lab-WPA3"
    sae_password="Lab-Only-Password-123"
    key_mgmt=SAE
    ieee80211w=2
}
```

Verification:

```bash
# Purpose: start the AP with debug output and watch the SAE exchange
sudo hostapd /etc/hostapd/hostapd.conf -d

# Purpose: confirm the client used SAE and PMF
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'

# Purpose: inspect the RSN element advertised by your own AP
iw dev wlan0 scan | grep -A 12 'SSID: Lab-WPA3'
```

Expected `key_mgmt=SAE` and a pairwise cipher of CCMP or GCMP. Debug output from hostapd shows the commit and confirm messages before the 4-Way Handshake. If you see `key_mgmt=WPA2-PSK`, the client connected using legacy PSK, which means transition mode or a configuration mistake.

Wireshark filters for a capture of your own AP:

```text
eapol                                  # SAE and 4-Way Handshake frames
wlan.rsn.akm.type == 8                 # SAE AKM selector (may vary by Wireshark version)
wlan.fc.type_subtype==0x08             # beacons to inspect the RSN element
```

---

## 8. Status and deployment considerations

WPA3 adoption has been gradual. New devices certified since 2020 support it, but older hardware, IoT devices, and some enterprise clients do not. Transition mode is common but weakens the guarantee. Before deploying:

1. Inventory clients and drivers.
2. Upgrade AP firmware.
3. Choose separate SSIDs rather than transition mode where possible.
4. Require PMF and disable WPS and TKIP.
5. Verify with `iw` and `wpa_cli` that SAE is actually negotiated.

WPA3 is not a cure for all wireless threats. Rogue APs, phishing, compromised endpoints, and application-layer attacks remain. It does, however, fix the specific cryptographic weaknesses of WPA2-Personal.

---

## 9. Summary

WPA3 is the current Wi-Fi Alliance security certification, with three modes: Personal using SAE, Enterprise using stronger 802.1X profiles including a 192-bit mode, and Enhanced Open using OWE. SAE provides offline dictionary resistance and forward secrecy through a Dragonfly-style commit/confirm exchange. PMF is mandatory throughout. Transition modes preserve compatibility at the cost of downgrade risk, so separate SSIDs are preferred.

---

## References

- [Wi-Fi Alliance: Wi-Fi Protected Access 3](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [RFC 7664: Dragonfly Key Exchange](https://www.rfc-editor.org/rfc/rfc7664) — D. Harkins, IETF, November 2015. Accessed 2026-11-23.
- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110) — D. Harkins and W. Kumari, IETF, March 2017. Accessed 2026-11-23.
- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
