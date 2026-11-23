---
title: WPA3-Personal
aliases:
  - SAE
  - WPA3 SAE
tags:
  - network-security
  - wireless
  - cryptography
  - handshake
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA3-Personal

> [!info]+ Key idea
>
> WPA3-Personal replaces the PSK handshake with SAE, a Dragonfly-based password-authenticated key exchange. SAE prevents a passive observer from testing password guesses, provides forward secrecy, and requires PMF. The 4-Way Handshake still follows to derive traffic keys.

---

## 1. The problem SAE solves

WPA2-Personal's weakness is not the AES cipher; it is the handshake. A captured 4-Way Handshake can be used to test password guesses offline, because the exchange contains nonces and a MIC that act as a verification oracle. GPU clusters can test billions of guesses against captured handshakes.

SAE (Simultaneous Authentication of Equals), defined for Wi-Fi in IEEE 802.11 and based on RFC 7664 (Dragonfly), removes that oracle. An attacker who only listens learns values that are masked by fresh randomness and cannot be used to check a password. To guess a password, the attacker must actively interact with a participant, and those attempts can be detected and rate-limited.

---

## 2. Groups and the password element

SAE works in a mathematical group. WPA3 deployments normally use elliptic curve groups:

| Group | Curve | Security level |
|---|---|---|
| 19 | 256-bit elliptic curve | ~128-bit security, mandatory to support |
| 20 | 384-bit elliptic curve | ~192-bit security |
| 21 | 521-bit elliptic curve | ~256-bit security |

Finite-field groups also exist but elliptic curves are preferred for efficiency.

Before the exchange, both sides derive a Password Element (PWE) from the password and the SSID. The derivation repeatedly hashes the password and SSID into a candidate group element until a valid one is found, a process sometimes described as "hunting and pecking". The number of iterations depends on the hash output and the group, but both sides arrive at the same PWE because they use the same inputs and algorithm.

The PWE is not sent over the air. It is the shared secret basis from which the exchange is built. Because it depends on the SSID, the same password on a different network name produces a different PWE.

---

## 3. The SAE exchange in detail

SAE consists of two phases: Commit and Confirm. Each side produces one message in each phase.

```mermaid
sequenceDiagram
    participant STA as Supplicant (client)
    participant AP as Authenticator (AP)
    Note over STA,AP: Both derive PWE from password + SSID
    Note over STA: choose random r1, mask with PWE
    Note over AP: choose random r2, mask with PWE
    STA->>AP: Commit: scalar s1 = r1 + PWE mod q, element E1 = -r1*PWE
    AP->>STA: Commit: scalar s2 = r2 + PWE mod q, element E2 = -r2*PWE
    Note over STA: shared = (s1)*E2 or equivalent DH result
    Note over AP: shared = (s2)*E1 or equivalent DH result
    STA->>AP: Confirm: token = H(shared, E1, E2, s1, s2, commit messages)
    AP->>STA: Confirm: token = H(shared, E2, E1, s2, s1, commit messages)
    Note over STA,AP: compare tokens, derive PMK = KDF(shared)
    AP->>STA: 4-Way Handshake Msg 1 with ANonce
    STA->>AP: Msg 2 with SNonce and MIC
    AP->>STA: Msg 3 with GTK and MIC
    STA->>AP: Msg 4 with MIC
    Note over STA,AP: keys installed, controlled port open
```

### Commit phase

Each side picks a fresh random scalar `r` and computes a masked scalar and element using the PWE. The masking ensures that the transmitted values do not reveal whether a guessed password is correct: for any candidate password, an attacker can find random values that would produce the observed commit message. There is no way to distinguish the right password from a wrong one by passive inspection.

On receipt, each side combines its own scalar with the peer's element to compute a shared secret. The mathematics of the group makes both sides arrive at the same value without ever transmitting it.

### Confirm phase

Each side computes a cryptographic hash over the shared secret and the exchange messages, and sends the resulting token. If both tokens match, both parties know:

- They derived the same shared secret.
- Therefore they used the same password and the same group parameters.
- The commit messages were not altered in transit.

A mismatch aborts the exchange.

### PMK and the 4-Way Handshake

From the shared secret, both sides derive a PMK using a key derivation function. Unlike WPA2-Personal, this PMK is fresh for every authentication and cannot be recomputed later from the password alone, because it also depends on the ephemeral random values. This is forward secrecy.

The ordinary 4-Way Handshake then runs. For WPA3, the EAPOL-Key descriptor version is 3 and the cipher suite is typically GCMP-256 (or CCMP-256 depending on negotiation), with HMAC-SHA384 used for the MIC and key derivation. The handshake confirms possession of the PMK and distributes the GTK as before.

---

## 4. Why offline dictionary attacks fail

Consider an attacker who captures the entire SAE and 4-Way Handshake exchange. To test a password guess, they would need to:

1. Derive a candidate PWE from the guess and SSID.
2. Find random scalars that produce the captured commit messages.
3. Derive the shared secret and check the confirm token.

Step 2 is computationally equivalent to solving a hard problem in the group. The masking property means that a guess cannot be verified from passive data. In contrast, WPA2's PSK handshake gives a direct MIC check for any guess.

The remaining attack avenue is online guessing: the attacker actively sends commit messages and observes whether confirm succeeds. Defences include:

- Rate limiting authentication attempts at the AP.
- Detecting repeated failed SAE exchanges with WIDS.
- Requiring PMF, which prevents an attacker from forcibly restarting the exchange with deauthentication frames.
- Using a strong password anyway, because SAE does not make weak passwords strong.

---

## 5. Security properties

WPA3-Personal provides:

- Offline dictionary resistance: passive capture cannot be used to test passwords.
- Forward secrecy: past sessions remain secret if the password is later compromised.
- Mutual authentication: both sides prove knowledge of the password.
- PMF mandatory: deauthentication and disassociation frames are protected.
- Strong ciphers: GCMP-256 or CCMP-256 with strong MIC algorithms.
- Active attack detection: failed SAE exchanges can be logged and rate-limited.

Limitations:

- Still password-based, so an attacker with close access can attempt online guessing.
- Transition mode (allowing both SAE and PSK on one SSID) reintroduces the WPA2 downgrade path.
- Dragonfly implementations have had side-channel and denial-of-service research findings; correct implementation and patching matter.
- OWE, not SAE, is used for open networks; OWE does not authenticate the AP.

---

## 6. Lab configuration and verification

AP configuration with hostapd:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-WPA3-Personal
hw_mode=a
channel=36
country_code=US
ieee80211w=2
wpa=2
wpa_key_mgmt=SAE
sae_password=Lab-Only-Password-123
sae_group=19
rsn_pairwise=CCMP
```

Notes:

- `wpa_key_mgmt=SAE` is the essential line; it selects WPA3-Personal.
- `ieee80211w=2` makes PMF mandatory, as required by WPA3.
- `sae_group=19` selects the 256-bit elliptic curve group; support depends on the hostapd build.
- `rsn_pairwise=CCMP` selects CCMP. GCMP-256 requires appropriate hardware and `rsn_pairwise=GCMP-256` where supported.

Client configuration with wpa_supplicant:

```ini
network={
    ssid="Lab-WPA3-Personal"
    sae_password="Lab-Only-Password-123"
    key_mgmt=SAE
    ieee80211w=2
}
```

Verification:

```bash
# Start the AP with debug output: hostapd prints SAE commit/confirm progress
sudo hostapd /etc/hostapd/hostapd.conf -d

# Start the client with debug output
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211 -d

# Confirm SAE was used, not PSK
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'

# Inspect the AKM suite in your own AP's beacon
iw dev wlan0 scan | grep -A 15 'SSID: Lab-WPA3-Personal'
```

Expected `key_mgmt=SAE`, `wpa_state=COMPLETED`, and a pairwise cipher of CCMP or GCMP. In the AP debug output, look for the commit and confirm phases completing before the 4-Way Handshake. If the client reports `key_mgmt=WPA2-PSK`, it connected via transition mode, which is not a pure WPA3 connection.

Wireshark filters on your own capture:

```text
eapol                                  # SAE and 4-Way Handshake frames
wlan.fc.type_subtype==0x08             # beacons to inspect the RSN element
```

Note that SAE itself is carried in authentication frames, not EAPOL frames. Wireshark decodes the SAE commit and confirm messages in the 802.11 Authentication frame body; the 4-Way Handshake that follows is EAPOL.

---

## 7. Transition mode warning

A network can advertise both SAE and PSK so that old clients can connect. This is convenient but insecure: an attacker can impersonate an AP that offers only PSK and induce a WPA3-capable client to use the weaker handshake, whose captured frames can then be attacked offline.

Better designs:

- Use a pure SAE SSID for modern clients.
- Create a separate legacy SSID on a different VLAN for old devices, with strict firewall rules.
- Disable legacy SSIDs as soon as the devices are replaced.

---

## 8. Summary

WPA3-Personal uses SAE, a Dragonfly-based exchange, to prove knowledge of a password without exposing a testable value. Both sides derive a shared secret from the password element and ephemeral scalars, confirm it with a hash, and derive a fresh PMK that provides forward secrecy. The 4-Way Handshake then distributes traffic keys. PMF is mandatory, offline dictionary attacks are blocked, and online guessing can be rate-limited. Avoid transition mode when security matters.

---

## References

- [Wi-Fi Alliance: Wi-Fi Protected Access 3](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [RFC 7664: Dragonfly Key Exchange](https://www.rfc-editor.org/rfc/rfc7664) — D. Harkins, IETF, November 2015. Accessed 2026-11-23.
- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
- [wpa_supplicant.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — hostap project, current. Accessed 2026-11-23.
