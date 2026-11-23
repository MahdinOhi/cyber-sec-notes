---
title: Wireless Password Attacks
aliases:
  - Wi-Fi Password Cracking
  - WPA Handshake Cracking
  - PSK Guessing
tags:
  - network-security
  - wireless-security
  - credentials
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Password Attacks

> [!info]+ Key idea
>
> Wireless password attacks try to recover the pre-shared key of a WPA/WPA2-Personal network, usually by capturing a four-way handshake or PMKID and testing password guesses offline. The attack is offline, so the AP sees only a normal connection, which makes strong passwords and WPA3 the practical defences.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Only attack access points you own, using your own passphrases and isolated lab hardware, or analyse a prepared capture with a dummy key such as `Lab-Only-Password-123`. Never guess passwords for nearby, public, or third-party networks, and never collect real credentials. The [[WPS-Weaknesses]] note covers a separate design flaw and is documented for defence only.

## 1. What makes Wi-Fi passwords attackable

Unlike an online login service, a WPA2-Personal network does not lock an account after failed attempts. The password is never sent over the air. Instead, both sides prove knowledge of it through the four-way handshake of [[WPA2]], and an observer who records that handshake can test guesses privately, without generating further traffic. This is an offline dictionary attack (trying likely passwords from a list until one matches) and it is limited only by the attacker's computing power and the quality of the wordlist.

Three families of wireless password attack are worth distinguishing:

- Offline PSK guessing against WPA/WPA2-Personal using a captured handshake or PMKID.
- WEP key recovery, which exploits a broken cipher and is historical.
- WPS PIN brute force, a design flaw in an adjacent setup protocol; see [[WPS-Weaknesses]].

Enterprise networks ([[WPA2-Enterprise]], [[WPA3-Enterprise]]) use unique per-session keys from [[IEEE-802.1X]] and do not expose a single shared password to offline guessing in this way.

## 2. Prerequisites and related notes

Read [[WPA]], [[WPA2]], [[WPA2-Personal]], [[WPA3-Personal]], [[Wireless-Authentication]], [[Wireless-Eavesdropping]], and [[Deauthentication-Attacks]] first. The four-way handshake is the centrepiece; this note refers to the EAPOL-Key frames it produces.

## 3. Frames and fields involved

| Frame or element | 802.11 type/subtype or protocol | Role in password attacks |
|---|---|---|
| Beacon | type 0, subtype 8, RSN IE | Advertises authentication and cipher suites |
| Authentication | type 0, subtype 11 | Open-system exchange precedes association |
| Association Request/Response | type 0, subtype 0/1 | Establishes the link |
| EAPOL-Key message 1 | data frame, EAPOL | Contains ANonce from the AP |
| EAPOL-Key message 2 | data frame, EAPOL | Contains SNonce and MIC from the client |
| EAPOL-Key message 3 | data frame, EAPOL | Contains install flag, GTK, MIC |
| EAPOL-Key message 4 | data frame, EAPOL | Confirmation |
| PMKID (RSN IE, optional) | Beacon or Probe Response | Allows an attack without capturing a full handshake |

The EAPOL-Key frames are carried inside data frames, so a capture needs a monitor-mode adapter on the correct channel to record them. The Pairwise Master Key (PMK) is derived from the passphrase and SSID; the four-way handshake derives a fresh Pairwise Transient Key (PTK) from the PMK plus two nonces and the MAC addresses. Message 2 contains a MIC (message integrity code) computed with the PTK, which gives an offline verifier: if a guessed passphrase produces a PTK whose MIC matches, the guess is correct.

The PMKID is an optional field in the RSN Information Element of some APs. When present, it is derived from the PMK and the BSSID, so an attacker can test guesses against a single beacon — no client and no handshake needed. This is why disabling PMKID caching (where the vendor exposes that option) and moving to WPA3 reduces exposure.

## 4. Normal versus abnormal behaviour

Normal: a client joins, one four-way handshake appears, and a PMKID may appear in beacons. Abnormal from a defender's viewpoint:

- repeated authentication and association from one source followed by many handshakes in a short period, often because an attacker is forcing reconnections with [[Deauthentication-Attacks]];
- an unusual number of association requests from a single MAC;
- a client that associates but never sends data, characteristic of handshake harvesting.

Note that the offline guessing itself is invisible: it happens on the attacker's computer. Only the handshake collection is observable on the air.

## 5. Attack mechanism and prerequisites

The practical flow for an authorised lab test is:

1. Capture a four-way handshake (or PMKID) from your own AP using monitor mode and Wireshark or [[Aircrack-ng]] tools. If no client is joining, deauthenticate your own client to force a reconnect.
2. Verify the capture contains all four EAPOL messages for the same BSSID and client, using the Wireshark filter `eapol`.
3. Run an offline guessing tool such as [[Aircrack-ng]] or [[hcxtools]] with a wordlist against the capture. The tool derives a PTK for each candidate passphrase and checks the MIC.
4. Success is reported when a candidate matches. A weak passphrase such as `password123` falls quickly; a long random passphrase does not.

Prerequisites: radio proximity, monitor mode, correct channel, and a capture containing the handshake or PMKID. Root cause: a low-entropy shared secret combined with an offline verifier. The protocol is doing what it was designed to do; the password is the weak link.

WEP cracking is different: the RC4-based cipher and short IV space allow key recovery after enough packets, and WEP should be treated as unsecured. WPA-TKIP has weaknesses that make some cracking scenarios possible, which is why WPA2 with AES-CCMP or WPA3 should be used.

## 6. Security weakness and impact

Low entropy is worth quantifying. A passphrase built from a 20,000-word list carries roughly 14 bits per word, so four randomly chosen words give about 57 bits; a short keyboard passphrase can offer far less. Because an offline guesser can test candidates at high speed, length and randomness matter more than symbol-substitution rules. This is why [[WPA3-Personal]] with a long passphrase is recommended over a short "complex" one.

Other contributing factors:

- Offline verifiability: the handshake MIC allows unlimited guesses at local speed.
- Offline verifiability: the handshake MIC allows unlimited guesses at local speed.
- Shared secret: every user of a WPA2-Personal network holds the same credential, so one compromise exposes all.
- PMKID exposure: some APs leak enough material in a beacon to skip handshake capture entirely.

Impact: unauthorised network access, ability to decrypt captured traffic (see [[Wireless-Eavesdropping]]), lateral movement from the wireless segment, and credentials reused elsewhere. [[KRACK-Fundamentals]] is a different class of attack that does not recover the password, as the KRACK researchers explicitly note.

Limitations: WPA3-Personal uses SAE (Simultaneous Authentication of Equals), which resists passive offline guessing; an attacker must interact with each guess, making the attack slow and detectable. Enterprise modes avoid a shared password entirely.

## 7. Detection methods

Wireless detection targets the handshake-harvesting stage, not the offline computation.

Kismet can alert on authentication or association floods when many such frames appear in a short time; the exact alert names and thresholds are version-dependent (see References). [[Wireless-Intrusion-Detection]] combines this with BSSID inventory and signal correlation.

Wireshark filters applied to your own capture:

```text
eapol
wlan.fc.type == 0 && wlan.fc.subtype == 11
wlan.fc.type == 0 && wlan.fc.subtype == 0
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.ssid == "LabNet"
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
```

The `eapol` filter shows the four-way handshake; a single complete handshake is normal, but many in a minute suggests forced reconnections. Subtype 11 counts authentication attempts, subtype 0 counts associations, and subtype 12 (deauthentication) often precedes both when an attacker is forcing handshakes. `wlan.ssid` and `wlan.sa` scope the view to your BSS. Correlate: a deauthentication spike followed immediately by repeated EAPOL exchanges is the classic signature of handshake harvesting.

Monitor mode and channel are essential: a managed client never sees EAPOL frames from other devices, and a sensor on the wrong channel sees nothing. Place sensors on every channel used by your WLAN.

## 8. Prevention and mitigation

- Use [[WPA3-Personal]] with SAE and a long, unique passphrase; this is the single strongest change for personal networks.
- Prefer [[WPA2-Enterprise]] or [[WPA3-Enterprise]] with [[IEEE-802.1X]], [[EAP]], and [[RADIUS]] so there is no shared password; see [[Strong-Wireless-Authentication]].
- Disable WPS and the router PIN; see [[WPS-Weaknesses]].
- Disable PMKID caching where the vendor allows it.
- Enable [[Protected-Management-Frames]] so forced deauthentication is harder.
- Never reuse the Wi-Fi passphrase as a password for other systems.
- Segment the wireless network with [[Wireless-Network-Segmentation]] so a guessed key does not grant access to everything.

Mitigation after a suspected attack: rotate the passphrase, check for unauthorised devices, review DHCP and authentication logs, and move to enterprise authentication. Note that changing the password does not fix KRACK; that requires patches (see [[KRACK-Fundamentals]]).

## 9. Defensive detection and mitigation exercise

Objective: capture a handshake from your own AP, confirm what an offline guesser can verify, then adopt WPA3 and confirm the exposure shrinks.

1. Configure your lab AP with SSID `LabNet`, channel 6, WPA2-Personal, and a deliberately weak dummy passphrase `Lab-Only-Password-123`. This passphrase is for the lab only.
2. Start a monitor-mode capture on the correct channel: `sudo tshark -i wlan0mon -w /tmp/lab-handshake.pcapng`.
3. Associate your own client, then use your own deauthentication tool against that client to force a reconnect. In Wireshark apply `eapol` and verify that four EAPOL-Key messages for one handshake are present.
4. Using [[Aircrack-ng]] or [[hcxtools]] with a small wordlist that includes the dummy passphrase, confirm that the capture permits an offline match. This is purely a validation of your own lab credential.
5. Detection check: in Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 12` and then `eapol`; document the deauthentication-then-handshake sequence that an IDS would alert on. In Kismet, look for an authentication-related alert.
6. Mitigate: reconfigure the AP to WPA3-Personal with a long random passphrase, update the client, and repeat the capture. Confirm that the captured SAE exchange no longer yields a matchable PSK with the dictionary approach and that the client still connects normally.
7. Write a short comparison of exposure before and after.

Verification: you should have a capture with a complete `eapol` handshake, a documented detection signature, and a second capture showing WPA3 behaviour. Cleanup: remove all wordlist outputs, stop the capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and restore AP settings.

## 10. Limitations and current practice

Handshake capture can fail if the client does not reconnect or if the adapter is on the wrong channel. PMKID attacks depend on AP support. WPA3-SAE resists passive guessing but is not immune to all attacks if a weak password is chosen or if an attacker can actively interact many times. Current best practice is enterprise authentication with certificates, long unique credentials, and WPA3, backed by monitoring for handshake-harvesting patterns.

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wi-Fi Alliance — WPA3 Specification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Aircrack-ng Documentation](https://www.aircrack-ng.org/doku.php) — Aircrack-ng Team, current. Accessed 2026-11-23.
- [hcxtools Repository](https://github.com/ZerBea/hcxtools) — ZerBea, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Brute Force, Technique T1110](https://attack.mitre.org/techniques/T1110/) — MITRE, current. Accessed 2026-11-23.
