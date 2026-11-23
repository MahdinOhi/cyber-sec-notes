---
title: WPS Weaknesses
aliases:
  - Wi-Fi Protected Setup Flaws
  - WPS PIN Brute Force
  - WPS Lockout Bypass
tags:
  - network-security
  - wireless-security
  - vulnerability
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPS Weaknesses

> [!info]+ Key idea
>
> Wi-Fi Protected Setup (WPS) was designed to make joining a home network easy, but its PIN method has a fatal design flaw: the last digit is a checksum and the protocol reveals whether the first half of the PIN is correct. This reduces an apparent 100 million guesses to about 11,000, and many routers historically had no effective lockout.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Study and test WPS only against an access point you own, with a dummy configuration, in an isolated lab, or in a prepared capture. Never brute-force the PIN of a nearby or third-party router. This note documents the design flaw so you can disable it; it is not a guide for attacking real equipment.

## 1. Background: what WPS is

Wi-Fi Protected Setup is a Wi-Fi Alliance certification programme introduced to simplify connecting consumer devices to a WLAN. Instead of typing a long passphrase, a user can press a button on the router (Push Button Configuration, PBC) or enter an eight-digit PIN printed on the router label. The PIN method is implemented through the EAP-WSC (Wi-Fi Simple Configuration) method, carried in EAP messages inside the WLAN authentication exchange.

The flaw in the PIN method was publicly disclosed in December 2011 by Stefan Viehböck and independently reported through CERT/CC as vulnerability note VU#723755, with CVE-2011-5053 assigned. The CERT advisory states the issue plainly: the design lets an attacker know when the first half of the PIN is correct, and the last digit is a checksum, reducing the effective search from 10^8 to 10^4 + 10^3, or 11,000 attempts. Many devices also lacked a proper lockout policy.

## 2. Prerequisites and related notes

Read [[Wireless-Password-Attacks]], [[WPA2-Personal]], [[Wireless-Authentication]], and [[Secure-Access-Point-Configuration]] first. The attack targets the setup protocol surrounding WPA2-Personal, not the WPA2 encryption itself.

## 3. Protocol mechanism and fields

WPS runs as an EAP method (EAP type 254, expanded type for WSC) between a client (enrollee or registrar) and the AP. The exchange consists of messages labelled M1 through M8. The PIN is split into two halves during validation:

| PIN component | Digits | Security consequence |
|---|---|---|
| First half | 4 digits | Validated first; 10,000 possibilities |
| Second half | 3 digits | Validated next; 1,000 possibilities |
| Checksum | 1 digit | Computed from the first seven digits, not guessed |

The total PIN is eight digits, but only seven are unknown. More importantly, when a PIN guess is wrong, the AP sends an EAP-NACK (negative acknowledgement) in a way that reveals whether the first four digits were correct. An attacker can therefore brute-force the four-digit first half in at most 10,000 attempts, then the three-digit second half in at most 1,000 attempts, for roughly 11,000 total — a tiny number compared with 100 million.

Relevant observable elements:

| Observable | Where it appears | Detection value |
|---|---|---|
| WPS Information Element | Beacon and Probe Response | Shows WPS is enabled on your AP |
| EAP type 254 (WSC) | EAPOL/EAP frames | Indicates WPS negotiation in progress |
| Repeated EAP failures | `eapol` / RADIUS logs | Suggests PIN guessing |
| Configuration change | AP management logs | PIN success can reveal the WPA passphrase |

On a network where WPS is enabled, a successful PIN attack returns the current WPA passphrase to the attacker, because the registrar exchanges configuration information that includes the network key. CERT also noted that some devices entered a denial-of-service condition under brute force and needed a reboot.

## 4. The lockout question — defensive knowledge

The practical feasibility of PIN brute force depends heavily on lockout behaviour:

- No lockout: an attacker can complete roughly 11,000 attempts in hours. This was the common and most dangerous case reported in 2011.
- Time-based lockout: a vendor may lock for five minutes after several failures. CERT's vendor information includes an example of a device that locked for five minutes after five retries, which stretched a full search to an estimated 189 hours.
- Attempt-based lockout: the Wi-Fi Alliance recommendation recorded in the CERT vendor information was to lock the AP after ten faulty PIN attempts until the user resets the lock through the management interface or reboots the device.
- Bypass patterns: attackers have historically tried changing their apparent MAC address between attempts or waiting out short timers, which is why a robust lockout must be tied to the device and must require an explicit administrative reset rather than a simple timeout.

For defenders, the lesson is twofold. First, lockout slows but does not fix the design flaw. Second, the only reliable mitigation is to disable the PIN method entirely — preferably disabling WPS altogether. A lockout that merely waits a fixed time is weak, because an attacker can pause and resume; a robust design requires an administrator to clear the state. Lockouts also create a denial-of-service opportunity, since an attacker who can trigger repeated failures may lock out the legitimate owner. Weigh this trade-off when choosing between lockout settings and simply turning WPS off.

## 5. Normal versus abnormal behaviour

Normal: a user presses the WPS button or enters the PIN once, the M1–M8 exchange completes, and the device joins. A WPS Information Element is present in beacons if WPS is enabled. Abnormal: hundreds or thousands of EAP-WSC exchanges in a short time, mostly ending in EAP-NACK, often from a single client MAC; a WPS Information Element on an AP that should have WPS disabled; or an AP that reboots unexpectedly during a guess flood.

## 6. Attack mechanism, weakness, and impact

The root cause is a protocol design flaw, not a weak password chosen by a user. The PIN's small effective keyspace and the first-half oracle make exhaustive search practical. Secondary factors include missing or weak lockout and the fact that success discloses the WPA passphrase.

Prerequisites: radio proximity to the target AP, WPS enabled with the external registrar/PIN method, and tools that implement the WSC message sequence. The OFFLINE offline guessing described in [[Wireless-Password-Attacks]] is not involved; this is an online protocol attack against the setup method.

Impact: full compromise of the WLAN passphrase, unauthorised access, ability to decrypt traffic, configuration changes, and denial of service on some devices. Because many users reuse passwords, the exposed passphrase may affect other accounts.

## 7. Detection methods

Kismet inventories APs and can show the WPS Information Element in beacon details; it is useful for auditing whether WPS is enabled on any of your own APs. It does not by itself detect PIN guessing, so correlate with EAP failures.

Wireshark filters on your own capture:

```text
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.ssid == "LabNet"
eapol
eapol && eap.type == 254
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

The first filter lists beacons; expand one and inspect the WPS Information Element to confirm whether WPS is enabled on your AP. The `eapol` filter shows authentication frames; adding `eap.type == 254` isolates WSC traffic. A long series of these exchanges ending in failure is the signature of PIN guessing. `wlan.sa` and `wlan.da` scope the view to the suspected client and AP, and the deauthentication filter (subtype 12) can show an attacker forcing reconnects; some devices under PIN brute force enter a denial-of-service state and reboot. On enterprise APs, RADIUS or AP system logs may record repeated WPS failures and lockout events — check those as well.

Monitor mode is required to capture beacons and EAP frames from other devices. The channel must match the AP; WPS frames are short and easily missed by a hopping sensor.

## 8. Prevention and mitigation

- Disable WPS entirely in the AP management interface, or at minimum disable the external registrar / router PIN / PIN method. CERT lists these as the effective workaround and notes vendor label differences.
- If WPS is required for a specific device, prefer Push Button Configuration and keep it disabled afterwards.
- Update AP firmware; vendors have released fixes that implement lockout and, on newer hardware, remove or deprecate vulnerable WPS modes.
- Use [[WPA2-Personal]] with a long passphrase or, better, [[WPA3-Personal]] or [[WPA2-Enterprise]] — see [[Strong-Wireless-Authentication]].
- Audit periodically with [[Wireless-Security-Auditing]] and [[Kismet]] to confirm no AP in your inventory advertises WPS.
- Monitor AP logs for lockout events and repeated WPS failures.

Mitigation after a suspected attack: disable WPS, rotate the WPA passphrase because it may have been disclosed, update firmware, and review clients that joined unexpectedly.

## 9. Defensive detection and mitigation exercise

Objective: verify whether your own lab AP advertises WPS, observe the WSC exchange in a capture, then disable WPS and verify it disappears from beacons.

1. Configure your lab AP with SSID `LabNet`, channel 6, WPA2-Personal, passphrase `Lab-Only-Password-123`, and (temporarily) WPS enabled with the PIN method.
2. Capture beacons on a monitor-mode adapter locked to channel 6: `sudo tshark -i wlan0mon -w /tmp/lab-wps.pcapng`.
3. In Wireshark apply `wlan.fc.type == 0 && wlan.fc.subtype == 8 && wlan.ssid == "LabNet"`, expand a beacon, and locate the WPS Information Element. Record that WPS is enabled.
4. With your own client, initiate a WPS PIN attempt using a deliberately wrong PIN so that you can see the M1–M8 exchange and EAP-NACK frames. Apply `eapol && eap.type == 254`. Do not attempt more than a few guesses; the purpose is to observe the protocol, not to brute force.
5. Check the AP's log for failed WPS attempts and note any lockout behaviour (for example a five-minute timer or a ten-attempt lock). Record the observed policy.
6. Mitigate: disable WPS / external registrar in the AP interface. Capture beacons again and confirm the WPS Information Element no longer appears. Repeat the client attempt and confirm no WSC exchange occurs.
7. Rotate the lab passphrase as a final hygiene step and document the change.

Verification: two beacon captures, one with and one without the WPS IE, plus a log excerpt showing the lockout policy. Cleanup: stop capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and leave WPS disabled.

## 10. Limitations and current practice

Newer routers and WPA3-certified devices have largely removed or disabled the vulnerable PIN method, so the attack is most relevant to older consumer hardware still in service. Lockout policies vary widely between vendors, and some implementations historically could be disrupted by the brute-force traffic itself. Current guidance from CISA and NIST is to disable WPS and use strong modern authentication; the design flaw itself was never fixable by a longer Wi-Fi passphrase.

## References

- [VU#723755 — WiFi Protected Setup (WPS) PIN brute force vulnerability](https://www.kb.cert.org/vuls/id/723755) — CERT/CC (Carnegie Mellon University SEI), original release 2011-12-27, last revised 2012-05-10. Accessed 2026-11-23.
- [CVE-2011-5053](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-5053) — MITRE, 2011. Accessed 2026-11-23.
- [Wi-Fi Protected Setup](https://www.wi-fi.org/discover-wi-fi/wi-fi-protected-setup) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Brute Force, Technique T1110](https://attack.mitre.org/techniques/T1110/) — MITRE, current. Accessed 2026-11-23.
