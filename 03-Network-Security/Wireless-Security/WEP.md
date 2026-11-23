---
title: WEP
aliases:
  - Wired Equivalent Privacy
  - WEP Security
tags:
  - network-security
  - wireless
  - cryptography
  - obsolete
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WEP

> [!info]+ Key idea
>
> Wired Equivalent Privacy (WEP) was the original 802.11 security protocol. It used the RC4 stream cipher with a short 24-bit initialisation vector and a weak CRC integrity check. Published attacks made key recovery practical in minutes, so WEP is obsolete and must never be used.

> [!warning]+ Historical and lab only
>
> This note explains WEP so you can recognise it and understand why it failed. Do not enable WEP on any network you operate, including a lab, unless you are deliberately demonstrating the attack in an isolated environment with no real traffic. Never test against a network you do not own.

---

## 1. Historical background

WEP was part of the original IEEE 802.11 standard published in 1997. Its goal was modest: to give wireless users privacy "equivalent to a wired LAN". At the time, designers assumed that the difficulty of physically tapping a wire would translate into a similar difficulty of observing radio traffic. They also worked within export restrictions on cryptography that limited key sizes.

Those assumptions were wrong on both counts. Radio is easier to observe than a wire, and the cryptographic design had flaws that researchers discovered quickly. In 2000 and 2001, several attacks were published, including the Fluhrer-Mantin-Shamir (FMS) attack, which exploits the way WEP chooses initialisation vectors. By 2003 the Wi-Fi Alliance had defined WPA as an interim replacement, and in 2004 IEEE 802.11i formally deprecated WEP in favour of RSN with CCMP.

WEP remains relevant today for one reason: old devices and misconfigured APs still exist. Recognising WEP and removing it is part of a wireless audit.

---

## 2. How WEP worked

WEP protected data frames at the MAC layer using the RC4 stream cipher. RC4 generates a pseudorandom byte stream from a key; the sender XORs this stream with the plaintext to produce ciphertext, and the receiver XORs with the same stream to recover the plaintext.

### Key and IV structure

- Secret key: 40 bits in the original design (5 octets), later extended to 104 bits (13 octets) by vendors as "WEP2" or "128-bit WEP". The effective strength was never close to the advertised number.
- Initialisation vector (IV): 24 bits, transmitted in plaintext in the frame header. The IV was combined with the secret key to form the per-packet RC4 key: `key = IV || secret key`.
- The IV was intended to make each packet use a different keystream, avoiding the dangers of reusing a stream cipher key.

### Integrity check

WEP used CRC-32 (Cyclic Redundancy Check, a 32-bit error-detection code) as its Integrity Check Value (ICV). The sender computed the CRC over the plaintext, appended it, and encrypted the result. The receiver decrypted, recomputed the CRC, and compared.

CRC-32 detects accidental transmission errors but is not a cryptographic integrity mechanism. It is linear, which means an attacker who knows the plaintext can compute the CRC of a modified message without knowing the key.

### Encryption process

1. Compute the CRC-32 ICV over the plaintext data.
2. Append the ICV to the plaintext.
3. Choose a 24-bit IV and prepend it to the secret key to make the RC4 key.
4. Generate the RC4 keystream and XOR it with the plaintext plus ICV.
5. Transmit the IV in the frame header and the ciphertext in the frame body, setting the Protected Frame bit.

```mermaid
flowchart LR
    P["Plaintext data"] --> C["Compute CRC-32 ICV"]
    C --> A["Append ICV to plaintext"]
    K["IV 24 bits + secret key 40 or 104 bits"] --> RC["RC4 keystream generator"]
    RC --> X["XOR"]
    A --> X
    X --> F["Ciphertext frame with IV in header"]
```

The diagram shows the entire protection scheme. Notice that the IV is sent in the clear and the integrity value is a simple CRC, both of which turned out to be fatal weaknesses.

### Shared Key authentication

WEP also defined an authentication mechanism. The AP sent a random challenge, and the client encrypted it with WEP and returned it. Because the challenge and the encrypted response are both visible, and because RC4 keystreams can be recovered, this exchange leaked information about the keystream. Shared Key authentication made WEP weaker, not stronger. Modern networks use Open System authentication even when WEP is (incorrectly) enabled.

---

## 3. Why WEP failed

WEP's failures are a textbook example of how not to design a cryptographic protocol.

- The IV is only 24 bits. There are 2^24, or about 16.7 million, possible IVs. On a busy network, IVs repeat within hours or minutes. When an IV repeats, the same keystream is reused, and XORing two ciphertexts with the same keystream cancels it, leaving the XOR of the two plaintexts.
- IVs were not chosen carefully. Many implementations started at zero and incremented sequentially, guaranteeing predictable reuse.
- Certain IVs are "weak" with RC4. The FMS attack showed that for a class of weak IVs, the first bytes of the RC4 keystream leak information about the secret key bytes. An attacker collecting enough packets with weak IVs can recover the key.
- The integrity check is linear and unkeyed. CRC-32 can be computed by anyone. An attacker can flip bits in a ciphertext and adjust the ICV accordingly without knowing the key, a technique known as bit-flipping.
- There is no replay protection. Captured frames can be retransmitted and will still decrypt correctly.
- There is no key management. Keys are static and must be typed into every device. Changing the key across an organisation is operationally painful, so it rarely happens.
- Shared Key authentication leaks keystream, as described above.

### The attacks in more detail

The FMS attack (2001) focuses on weak IVs where the first bytes have a specific pattern. For those IVs, the first output byte of RC4 is biased in a way that reveals a key byte with a useful probability. By collecting enough frames with such IVs, an attacker can guess key bytes one at a time. The attack was later improved by KoreK and by the PTW (Pyshkin-Tews-Weinmann) attack, which reduced the number of packets needed to tens of thousands and made key recovery a matter of minutes on ordinary hardware.

The chopchop attack does not recover the key directly. It exploits the CRC to decrypt a frame one byte at a time by sending modified frames to an AP and observing whether the AP accepts them. This can recover plaintext and, with fragmentation, be turned into arbitrary packet injection.

> [!note]+ Attacks mentioned for historical understanding
>
> This note describes the mechanism of known attacks so you understand why WEP is obsolete. It does not provide instructions for attacking any network. If you demonstrate these weaknesses, use a lab AP you own and a prepared capture, never a third-party network.

---

## 4. Detection and recognition

You can recognise WEP in tool output without running any attack.

- In `iw dev wlan0 scan` output, a network with `WEP:` and no `RSN:` or `WPA:` line is using WEP.
- In Wireshark, a beacon with no RSN information element and a Privacy bit set in Capability Information suggests WEP or a pre-RSN network.
- The Data frame body will show a WEP header: a 3-octet IV, a 1-octet Key ID/padding field, and a 4-octet ICV at the end.
- Legacy WEP data frames set the Protected Frame bit like modern frames, so that bit alone does not identify WEP.

```bash
# Purpose: check whether your own AP advertises WEP (for a lab audit)
iw dev wlan0 scan | grep -E 'SSID:|WEP:|RSN:|WPA:'

# Purpose: show the negotiated security on a lab client
wpa_cli -i wlan0 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'
```

A `key_mgmt=NONE` result with WEP configured indicates a legacy setup. On a modern network, expect `key_mgmt=WPA2-PSK` or `SAE`.

---

## 5. Lab configuration to illustrate WEP

If you must demonstrate WEP in an isolated lab, a `hostapd` configuration looks like this. Use only on a dedicated interface with no real traffic.

```ini
interface=wlan0
driver=nl80211
ssid=Lab-WEP-Legacy
hw_mode=g
channel=6
auth_algs=1
wep_default_key=0
wep_key0="LabOnlyKey12345"
```

Explanation:

- `auth_algs=1` selects Open System authentication; `2` would select Shared Key, which is weaker.
- `wep_default_key=0` selects key slot 0.
- `wep_key0` is a 5 or 13 character string for 40-bit or 104-bit WEP. The value shown is a dummy lab string, not a real secret.

Modern `hostapd` versions may require `wpa=0` and driver support for legacy modes. Many current drivers and distributions have removed WEP support entirely, which is a good sign of progress. If the AP refuses to start, use a prepared capture of a WEP network instead of changing drivers to force it.

> [!warning]+ Do not connect real clients
>
> A WEP lab AP should have no internet uplink and no real client devices. Put it on an isolated virtual interface and use a single test client. Delete any capture after the demonstration.

---

## 6. Mitigation and migration

There is no way to make WEP secure. The only correct action is to remove it.

- Replace WEP with WPA2-AES (CCMP) or WPA3. If a device cannot support these, replace the device.
- Disable WEP on all radios and SSIDs. Check dual-band APs separately; a 2.4 GHz radio may still be running WEP while the 5 GHz radio is WPA2.
- Disable WPS, which can reintroduce a weak key distribution path.
- After migration, change all administrative passwords on the affected devices, because a compromised WEP key may have exposed management traffic.
- Use WIDS to detect any remaining networks advertising WEP or no RSN element.
- Document the migration and verify with scans that no WEP SSID remains.

---

## 7. The legacy of WEP

WEP's failure taught the industry several lessons that shaped WPA2 and WPA3:

- Never reuse a stream cipher keystream; use a sufficiently long, unpredictable nonce or packet number.
- Use a keyed cryptographic integrity code, not a generic CRC.
- Include replay protection in the protocol design.
- Provide key management and rekeying rather than static keys.
- Authenticate management frames, because attacks do not need data confidentiality to be effective.

Every one of these lessons appears in the design of CCMP, the 4-Way Handshake, and PMF.

---

## 8. Summary

WEP protected early Wi-Fi with RC4, a 24-bit IV, a 40 or 104-bit static key, and a CRC-32 integrity check. Short IVs led to keystream reuse, weak IVs leaked key bytes, the CRC allowed tampering, and there was no replay protection or key management. Research attacks such as FMS, KoreK, and PTW made key recovery practical. WEP was formally deprecated by IEEE 802.11i and must be removed from every network.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [Weaknesses in the Key Scheduling Algorithm of RC4](https://link.springer.com/chapter/10.1007/3-540-45537-X_1) — S. Fluhrer, I. Mantin, A. Shamir, 2001. Accessed 2026-11-23.
- [Intercepting Mobile Communications: The Insecurity of 802.11](https://dl.acm.org/doi/10.1145/383259.383295) — N. Borisov, I. Goldberg, D. Wagner, ACM MobiCom, 2001. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
