---
title: KRACK Fundamentals
aliases:
  - Key Reinstallation Attacks
  - KRACK
  - WPA2 Nonce Reuse
tags:
  - network-security
  - wireless-security
  - cryptography
  - vulnerability
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# KRACK Fundamentals

> [!info]+ Key idea
>
> KRACK (Key Reinstallation Attack) is a flaw in how WPA2 implementations handle retransmitted handshake messages. By replaying message 3 of the four-way handshake, an attacker can trick a client into reinstalling a key it already uses, resetting the nonce and replay counter and causing keystream reuse that allows decryption and, for some ciphers, forgery.

> [!warning]+ Authorized use only — own equipment, patched lab versions, prepared captures
>
> Study KRACK using your own AP and clients, patched or deliberately vulnerable lab devices you own, or prepared captures. Never attack third-party networks. The defensive goal is to verify that your devices are patched, not to exploit real equipment. Do not reuse captured credentials or traffic outside the lab.

## 1. What KRACK is and why it matters

KRACK was discovered by Mathy Vanhoef and Frank Piessens and published in 2017 at the 24th ACM Conference on Computer and Communications Security (CCS); the research is also summarised at krackattacks.com. The researchers showed that the weakness is in the Wi-Fi standard's handling of key installation, not in a single product. Any correct implementation of WPA2 was potentially affected. They verified impact against Android, Linux, Apple, Windows, OpenBSD, MediaTek, Linksys and others.

The attack's central idea: a key should be installed exactly once. When a key is installed again, the secret key itself stays the same but the associated counters reset to zero. In WPA2's encryption protocols, those counters are used to build nonces (numbers used once) and to reject replays. Reusing a nonce with the same key destroys the security of the encryption.

Important scope facts from the original research:

- KRACK does not recover the Wi-Fi password.
- KRACK does not recover the fresh encryption key negotiated in the handshake.
- The attacker must be within radio range of both the victim and the real network.
- The formal proofs of the four-way handshake were not wrong: they proved secrecy and authenticity of the key, but did not model when the key is installed.

These facts matter because they distinguish KRACK from [[Wireless-Password-Attacks]]: it is a protocol-state attack, not a password attack.

## 2. Prerequisites and related notes

Read [[WPA2]], [[WPA2-Personal]], [[WPA2-Enterprise]], [[Wireless-Authentication]], [[Wireless-Eavesdropping]], and [[Deauthentication-Attacks]] first. Familiarity with AES-CCMP from [[WPA2]] and with the concept of a nonce from general cryptography is helpful. [[WPA3]] is relevant to mitigation but does not by itself remove the need to patch.

## 3. The four-way handshake, normally

The four-way handshake confirms that both parties know the Pairwise Master Key (PMK) and derives fresh keys for encrypting data. It uses EAPOL-Key frames, which are carried inside 802.11 data frames.

| Message | Sender | Key fields | Purpose |
|---|---|---|---|
| 1 | AP | ANonce (authenticator nonce) | Starts the exchange; fresh random number |
| 2 | Client | SNonce (supplicant nonce), MIC | Proves the client knows the PMK |
| 3 | AP | Install flag, ANonce, GTK, MIC | Distributes group key, tells client to install PTK |
| 4 | Client | MIC | Confirms installation to the AP |

The PTK (Pairwise Transient Key) is derived from the PMK, ANonce, SNonce, and both MAC addresses. A portion of the PTK, called the TK (temporal key), encrypts unicast traffic. The GTK (group transient key) encrypts multicast and broadcast traffic. Each encrypted frame carries a 48-bit packet number used as part of the nonce and as a replay counter.

```mermaid
sequenceDiagram
    participant AP as Lab AP (owned)
    participant ST as Lab client (owned)
    AP->>ST: Message 1: ANonce
    ST->>AP: Message 2: SNonce, MIC
    AP->>ST: Message 3: ANonce, install flag, GTK, MIC
    Note over ST: Derive PTK and install key once
    ST->>AP: Message 4: MIC
    Note over AP,ST: Data now encrypted with fresh PTK and zeroed counters
```

The diagram shows the correct behaviour: the client installs the key after message 3, and message 4 confirms it. The "install once" note is the property the original protocol did not enforce.

## 4. The flaw: retransmitted message 3

If message 3 is lost, the AP legitimately retransmits it, because the AP may not have received message 4. A correct client should recognise the retransmission and not reinstall the key. In vulnerable implementations, receiving message 3 again causes the key to be installed again, which resets the transmit packet number (the nonce) and the receive replay counter.

An attacker can force this situation by taking a man-in-the-middle position (for example using channel manipulation and forged deauthentication in your own lab), blocking message 4 so the AP retransmits message 3, and capturing and replaying that message until the victim reinstalls the key. The research notes that a channel-based MitM position alone does not decrypt traffic; it only lets the attacker delay, block, or replay frames. Decryption becomes possible only after the key reinstallation causes nonce reuse.

```mermaid
sequenceDiagram
    participant AP as Lab AP (owned)
    participant AT as Attacker (lab only)
    participant ST as Lab client (owned)
    AP->>ST: Message 1: ANonce
    ST->>AP: Message 2: SNonce, MIC
    AP->>ST: Message 3: ANonce, install flag, GTK, MIC
    Note over ST: Installs PTK, counters start at zero
    ST-->>AT: Message 4: MIC (attacker blocks it)
    AP->>ST: Message 3 retransmitted (AP did not see message 4)
    AT->>ST: Replay of Message 3 (same ANonce, replay counter)
    Note over ST: Reinstalls same PTK, nonce and replay counter reset
    ST->>AP: Encrypted data with reused nonce
    Note over AT: Keystream reuse enables decryption and replay
```

The critical arrows are the replayed message 3 and the note beneath it. The client does not notice anything wrong because the retransmitted message is legitimate: it has a valid MIC and the correct nonce. The reinstallation is invisible at the protocol level, which is why the flaw survived formal analysis and why detection relies on patch verification rather than live alerts.

## 5. Nonce reuse and why it is dangerous

A nonce is a value that must never repeat with the same key. In AES-CCMP, the nonce is built partly from the 48-bit packet number. Encryption produces a keystream that is combined with the plaintext. If the same key and nonce are used twice, the same keystream is produced. When a message with known content is encrypted under the reused keystream, an attacker can recover the keystream by XOR-ing known plaintext with ciphertext, and then decrypt other messages that used the same nonce. The research notes that finding packets with known content is not a problem in practice, so any packet should be assumed decryptable.

For TKIP and GCMP the impact is worse: nonce reuse can allow forging and injecting packets. GCMP is especially affected because it uses the same authentication key in both directions. Against Linux and Android using wpa_supplicant 2.4 and above (including Android 6.0 and higher, and wpa_supplicant 2.6), the research found an especially severe variant where the client installs an all-zero encryption key after a crafted sequence, making interception trivial. The researchers also found that the formal proofs did not cover key installation, explaining how a proven-secure handshake could still be attacked.

The same technique applies to other handshakes: the group key handshake, the Fast BSS Transition handshake (802.11r), the PeerKey handshake, TDLS, and Wireless Network Management Sleep Mode Response frames.

## 6. Assigned CVE identifiers

Each CVE describes a specific instance of key reinstallation. The following list is taken directly from the researchers' publication and is reproduced factually; no identifiers are invented.

| CVE | Reinstalled key or context |
|---|---|
| CVE-2017-13077 | Pairwise encryption key (PTK-TK) in the 4-way handshake |
| CVE-2017-13078 | Group key (GTK) in the 4-way handshake |
| CVE-2017-13079 | Integrity group key (IGTK) in the 4-way handshake |
| CVE-2017-13080 | Group key (GTK) in the group key handshake |
| CVE-2017-13081 | Integrity group key (IGTK) in the group key handshake |
| CVE-2017-13082 | Accepting a retransmitted FT Reassociation Request and reinstalling PTK-TK |
| CVE-2017-13084 | STK key in the PeerKey handshake |
| CVE-2017-13086 | TDLS PeerKey (TPK) in the TDLS handshake |
| CVE-2017-13087 | Group key (GTK) when processing a WNM Sleep Mode Response frame |
| CVE-2017-13088 | Integrity group key (IGTK) when processing a WNM Sleep Mode Response frame |

CERT/CC tracks the coordinated disclosure as VU#228519.

## 7. Normal versus abnormal behaviour

Normal: one message 3 per handshake installation, one key installation, packet numbers increasing monotonically from zero. Abnormal in a captured handshake: repeated message 3 frames with the same ANonce and the same or stale EAPOL replay counter, followed by data frames whose packet numbers restart from a low value. The abnormal behaviour is a state anomaly, not a malformed frame, so a simple signature is unreliable. Detection engineering therefore focuses on verifying that patches are installed and, where possible, on spotting repeated handshake retransmissions in captures.

## 8. Impact and limitations

Impact: decryption of client traffic, replay of unicast/broadcast/multicast frames, and forging with TKIP or GCMP. In practice this could expose credentials, cookies, and other data even on WPA2-only networks. HTTPS can still protect content when correctly implemented, but the research notes historical cases where HTTPS was bypassed in non-browser software and apps, so it is not a complete answer.

Limitations: the attacker must be in radio range of both client and network; the attack does not recover the password or the negotiated key; patched implementations that install a key only once are not vulnerable; home routers are generally affected only if they support 802.11r fast roaming or repeater/client functionality, while enterprise infrastructures more often do. Key point: patching the AP alone does not protect vulnerable clients, and patching clients alone does not protect vulnerable APs. Both sides must be updated for full protection.

## 9. Detection methods

Live detection is hard because the malicious replay is a valid handshake frame. Practical approaches:

- Verify patch status on all devices using vendor advisories, OS update records, and the detection scripts published by the researchers (their repository contains tools to test whether a 4-way handshake, group key handshake, or FT handshake implementation is vulnerable).
- Capture handshakes in your own lab and look for repeated message 3 with identical ANonce and replay counters using Wireshark.
- Use RF monitoring to identify an attacker operating a channel-based MitM near your lab; [[Kismet]] can inventory devices but does not specifically detect KRACK.

Wireshark filters on an authorised capture:

```text
eapol
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.ssid == "LabNet"
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
```

`eapol` shows the handshake frames; examine the EAPOL-Key replay counter and nonce fields for duplicates. The deauthentication filter (type 0, subtype 12) is useful because forged deauthentication is often used to force the reconnect that precedes the attack. `wlan.ssid`, `wlan.sa`, and `wlan.da` scope the analysis to your BSS and the devices you own. Monitor mode and correct channel selection are mandatory: EAPOL frames from other devices are invisible to managed-mode clients, and a sensor on the wrong channel records nothing.

## 10. Prevention and mitigation

- Apply vendor patches to every Wi-Fi client and AP; this is the primary fix and is backwards-compatible, so patched and unpatched devices still interoperate.
- Ensure key installation happens only once in the implementation; the researchers note that retransmitting message 3 with the same replay counter, or suppressing retransmissions, are implementation-level defences.
- Update wpa_supplicant, hostapd, operating systems, and router firmware; some vendors also addressed implementation-specific issues found during KRACK research (for example ANonce reuse in hostapd).
- Where appropriate, disable 802.11r fast roaming and repeater/client functionality on devices that cannot be patched, as a temporary mitigation.
- Move to [[WPA3-Personal]] or [[WPA3-Enterprise]] for stronger handshakes, but still patch: WPA3 devices need updates too.
- Do not rely on changing the Wi-Fi password; the research explicitly states that changing the password does not mitigate KRACK.
- Use TLS and VPNs for sensitive traffic as defence in depth, understanding that HTTPS alone is not a guaranteed fix.

[[Protected-Management-Frames]] helps against forged deauthentication used to set up the attack, but it does not fix the key-reinstallation flaw itself.

## 11. Defensive detection and mitigation exercise

Objective: verify patch status and understand the captured evidence, without exploiting any device you do not own.

1. Inventory the Wi-Fi devices in your lab: one AP, one or two clients. Record OS and firmware versions.
2. On each device, check the installed security updates against your vendor's KRACK advisory (for example the CERT/CC VU#228519 vendor list). Record patched or unpatched status.
3. Start a monitor-mode capture on the lab channel and associate a client: `sudo tshark -i wlan0mon -w /tmp/lab-krack.pcapng`.
4. In Wireshark apply `eapol`. Identify messages 1 to 4 and record the ANonce values and EAPOL replay counters for a single handshake. Confirm there is exactly one message 3 installation in a healthy handshake.
5. If you have a deliberately vulnerable lab image you own, run the researchers' detection scripts against it in an isolated network and record the result. Do not use the proof-of-concept exploit against any real device.
6. Mitigate: apply updates to each device, then repeat steps 3–5 and confirm the detection script reports the implementation as not vulnerable and the handshake behaves correctly.
7. Write a short report: which devices were affected, what was patched, and what evidence confirms the fix.

Verification: a patch-status table and a capture annotation showing normal handshake fields. Cleanup: remove any downloaded test scripts after use, stop capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore device settings.

## 12. Limitations and current practice

Capturing a KRACK attempt is difficult because the frames are legitimate retransmissions; patch verification is far more reliable than signature-based detection. Key reinstallation can also occur spontaneously when a handshake message is lost to noise, which is one reason the flaw was serious. Most modern devices are patched, but legacy Internet-of-Things equipment may remain vulnerable. Current research continues to examine key-installation correctness in security protocols, and Wi-Fi Alliance certification now tests for this class of flaw.

## References

- [Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2](https://doi.org/10.1145/3133956.3134027) — Mathy Vanhoef and Frank Piessens, Proceedings of the 24th ACM Conference on Computer and Communications Security (CCS), 2017, pp. 1313–1328. Accessed 2026-11-23.
- [KRACK Attacks website](https://www.krackattacks.com/) — Mathy Vanhoef, 2017 (updated 2018). Accessed 2026-11-23.
- [Research paper PDF](https://papers.mathyvanhoef.com/ccs2017.pdf) — Mathy Vanhoef and Frank Piessens, 2017. Accessed 2026-11-23.
- [VU#228519 — Wi-Fi Protected Access (WPA) Supplicant Vulnerabilities](https://www.kb.cert.org/vuls/id/228519) — CERT/CC, 2017. Accessed 2026-11-23.
- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
