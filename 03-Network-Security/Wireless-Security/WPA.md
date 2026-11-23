---
title: WPA
aliases:
  - Wi-Fi Protected Access
  - WPA with TKIP
tags:
  - network-security
  - wireless
  - cryptography
  - legacy
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA

> [!info]+ Key idea
>
> WPA was a 2003 interim standard that fixed WEP's worst problems while still running on old RC4-based hardware. It introduced TKIP, which added per-packet key mixing, sequence numbers, and the Michael integrity check. TKIP is now deprecated, so WPA is a legacy protocol that should be removed.

---

## 1. Why WPA existed

By 2000 it was clear that WEP was broken. The IEEE was still working on a permanent replacement, 802.11i, which would require new hardware because it used the AES block cipher. Millions of existing APs and cards only supported RC4 and could not be upgraded to AES in hardware.

The Wi-Fi Alliance therefore released an interim certification in 2003 called Wi-Fi Protected Access (WPA). It implemented a subset of the draft 802.11i standard and, crucially, could be deployed as a firmware upgrade on many WEP devices. When IEEE 802.11i was ratified in 2004, the Wi-Fi Alliance branded the interoperable full version as WPA2. The names are deliberately similar, which causes confusion: WPA is the old RC4/TKIP interim mode; WPA2 is the modern AES-CCMP mode.

> [!important]+ WPA then versus WPA today
>
> In 2003, WPA was a security improvement. In 2026, WPA with TKIP is a liability. The Wi-Fi Alliance and IEEE deprecated TKIP, and modern operating systems warn when a network uses it. Treat WPA as legacy.

---

## 2. TKIP: what it changed

Temporal Key Integrity Protocol (TKIP) was the core of WPA. It kept RC4 but wrapped it in a scheme designed to fix WEP's specific failures without requiring new encryption hardware.

### TKIP components

- Per-packet key mixing. Instead of concatenating a static key with a short IV, TKIP derives a different RC4 key for every packet from a temporal key, the transmitter's MAC address, and a 48-bit sequence number. This avoids the weak-IV problem because the effective key changes each packet.
- 48-bit TSC (TKIP Sequence Counter). The counter provides replay protection. A receiver rejects packets with a sequence number lower than the last one accepted.
- Michael MIC. A 64-bit keyed integrity check computed over the frame, replacing WEP's CRC. Michael is much better than CRC but is not as strong as the MIC in CCMP.
- Rekeying. TKIP derives fresh temporal keys from the master key, so long-lived static keys are no longer used directly for encryption.

### TKIP key hierarchy

TKIP keys are derived from the Pairwise Master Key (PMK) by the 4-Way Handshake. The PTK is split into several keys:

- KCK (Key Confirmation Key): used to compute the MIC on EAPOL-Key frames.
- KEK (Key Encryption Key): used to encrypt the GTK when it is distributed.
- Temporal Key (TK): 128 bits, used by TKIP for per-packet key mixing.
- Two 64-bit Michael MIC keys (one for each direction).

This is more sophisticated than WEP's single static key and is described further in [[WPA2-Personal]].

### Per-packet key mixing

The TKIP key mixing happens in two phases:

1. Phase 1 combines the 128-bit temporal key with the 48-bit TSC and the transmitter address to produce an intermediate 128-bit value.
2. Phase 2 combines that intermediate value with the TSC again to produce the 104-bit RC4 key (16 bytes, of which the first 3 bytes form a pseudo-IV and 13 bytes the RC4 secret).

The mixing uses byte rotations, additions, and S-box lookups designed to be cheap in firmware. The goal is to break the statistical relationship between the IV and the key that made WEP's FMS attack possible.

```mermaid
flowchart LR
    TK["128-bit Temporal Key"] --> P1["Phase 1 mixing"]
    TSC["48-bit TSC + transmitter MAC"] --> P1
    P1 --> P2["Phase 2 mixing"]
    TSC2["TSC bits"] --> P2
    P2 --> RC4["104-bit per-packet RC4 key"]
    RC4 --> ENC["RC4 encryption of frame + Michael MIC"]
```

The diagram shows the two-stage mixing. The important point is that the RC4 key changes for every packet, even though the temporal key stays the same for a session.

---

## 3. Authentication and key management

WPA supports the same two authentication models as WPA2:

- WPA-Personal: a pre-shared passphrase is converted into a PMK using PBKDF2-HMAC-SHA1 with the SSID as salt and 4096 iterations.
- WPA-Enterprise: 802.1X with EAP produces an MSK, of which the first 256 bits become the PMK.

In both cases the 4-Way Handshake then derives the PTK and distributes the GTK. The difference from WPA2 is the cipher suite: WPA uses TKIP for unicast and multicast, indicated by the WPA information element with vendor ID `00-50-F2` (Microsoft) and type 1, rather than the RSN element (ID 48) used by WPA2.

Because the WPA IE is vendor-specific rather than the standard RSN IE, a network that advertises only the WPA IE is a pre-standard network. Many APs in "WPA/WPA2 mixed mode" advertise both the WPA IE and the RSN IE, allowing either.

---

## 4. TKIP's weaknesses

TKIP was a pragmatic fix, not a perfect design. Researchers found several weaknesses.

- Michael MIC is only 64 bits and uses a simple structure. It was designed for hardware efficiency. An attacker who can send a few frames can forge the MIC for a short packet, though TKIP includes countermeasures.
- TKIP countermeasures. When the AP detects two MIC failures within 60 seconds, it tears down all TKIP associations for a minute. This makes forged MIC injection a denial-of-service technique.
- Beck-Tews attack (2008). By using the QoS channel and predicting parts of the per-packet key, attackers could decrypt small packets and eventually recover the MIC key, enabling injection of arbitrary packets.
- Lack of forward secrecy. Like WPA2-Personal with PSK, a captured handshake can be attacked offline if the passphrase is weak. TKIP does not fix the password problem.
- Replay windows. Although sequence numbers exist, implementations with loose replay windows can be exploited under certain conditions.

These attacks did not make TKIP as catastrophically broken as WEP, but they showed that it was a temporary measure. IEEE formally deprecated TKIP, and modern Wi-Fi certification does not allow it.

---

## 5. Recognising WPA and TKIP

```bash
# Purpose: check whether your own AP advertises a WPA IE or TKIP cipher
iw dev wlan0 scan | grep -E 'SSID:|WPA:|RSN:|TKIP|CCMP'

# Purpose: show the cipher your own client negotiated
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'
```

A WPA/TKIP network shows `WPA:` with `TKIP` and no `RSN:` line, or an RSN line listing TKIP as a pairwise cipher. A WPA2 network shows `RSN:` with `CCMP`. A network in mixed mode may advertise both.

In Wireshark, useful filters on your own capture include:

```text
wlan.wpa                    # frames containing the vendor-specific WPA information element
wlan.rsn.ie                 # frames containing the RSN information element
eapol                       # the 4-Way Handshake frames
```

The EAPOL-Key descriptor type for WPA/TKIP is 1 (RC4 descriptor), while WPA2/CCMP uses descriptor type 2 (AES descriptor). This is visible in Wireshark's EAPOL dissector.

---

## 6. Legacy configuration in hostapd

For a lab that must illustrate the legacy mode, a WPA-TKIP configuration is:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-WPA-Legacy
hw_mode=g
channel=6
wpa=1
wpa_key_mgmt=WPA-PSK
wpa_passphrase=Lab-Only-Password-123
wpa_pairwise=TKIP
```

Here `wpa=1` selects WPA and `wpa_pairwise=TKIP` selects TKIP. Modern hostapd builds and drivers may refuse this configuration because TKIP has been removed. That refusal is correct behaviour. Use a prepared capture rather than forcing legacy support onto a current system.

> [!warning]+ No production use
>
> Never run WPA/TKIP on a network that carries real data. If a legacy device requires it, isolate that device in a dedicated VLAN with strict firewall rules and plan its replacement.

---

## 7. Migration from WPA to WPA2/WPA3

A safe migration follows these steps:

1. Inventory all clients and identify which ones only support WPA/TKIP.
2. Replace or isolate those clients.
3. Change the AP from mixed mode to WPA2-AES only, verifying that all clients reconnect.
4. Enable PMF (802.11w) in optional mode first, then required once all clients support it.
5. If all clients support WPA3, move to WPA3-Personal or WPA3-Enterprise.
6. Scan the environment afterwards to confirm no WPA IE or TKIP cipher remains.

During any transition, avoid running WPA and WPA2 simultaneously for longer than necessary: an attacker can force clients onto the weaker suite.

---

## 8. Summary

WPA was a 2003 bridge between broken WEP and the coming 802.11i standard. Its TKIP protocol kept RC4 but added per-packet key mixing, a 48-bit sequence counter, the Michael MIC, and rekeying. These fixed WEP's worst problems but introduced weaknesses of their own, including the Beck-Tews attack and MIC countermeasure denial of service. TKIP is deprecated; use WPA2 with CCMP or WPA3 instead.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [IEEE Std 802.11i-2004: MAC Security Enhancements](https://standards.ieee.org/ieee/802.11i/3327/) — IEEE, 2004. Accessed 2026-11-23.
- [Practical Attacks against WEP and WPA](https://dl.acm.org/doi/10.1145/1658939.1658941) — M. Beck and E. Tews, ACM WiSec, 2009. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
