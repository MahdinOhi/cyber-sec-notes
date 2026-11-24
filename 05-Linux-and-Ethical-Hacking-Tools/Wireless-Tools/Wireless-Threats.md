---
title: Wireless Threats
aliases:
  - WiFi Threats
  - 802.11 Threat Landscape
tags:
  - wireless
  - threats
  - security
  - defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Threats

> [!info]+ Key idea
>
> Wireless threats fall into a few families: passive capture, impersonation, denial of service, and weak configuration. Understanding the family explains both the attack mechanism and the matching defense.

## 1. Fundamentals: a threat landscape

A threat is anything that can harm the security of a system, whether by reading data, changing it, or preventing legitimate use. In wireless networks the medium itself creates threats that wired networks do not face. The signal travels through the air, so an attacker does not need physical access to capture frames. The medium is shared, so one device can interfere with others. Management frames are traditionally unauthenticated, so they can be forged. These properties make the threat landscape distinctive and mean that defenses designed for wired networks do not transfer directly. A wired attacker usually needs a physical connection or a network foothold, while a wireless attacker may only need to be nearby with an adapter that supports monitor mode. This difference shapes both the attack surface and the way detection must be designed.

The main families are passive capture, in which an observer records frames without transmitting; impersonation, in which an attacker pretends to be a network or a client; denial of service, in which the attacker disrupts the radio link; and weak configuration, in which a network is technically functional but insecure. Each family has a different prerequisite, impact, and matching defense, so separating them makes an assessment much clearer. Password recovery belongs between passive capture and weak configuration: it starts with a captured handshake and ends with a guessed key. The Aircrack-ng workflow described in [[Aircrack-ng-Overview]] demonstrates this class in an owned lab, using only an access point and credentials you control.

This note organises the families and points to detailed notes for each. The defensive counterpart, which maps each threat to a control, is [[Wireless-Defense-Linux]], and the monitoring methods are in [[Wireless-Monitoring]]. Reading the families in order builds from the simplest threat, listening, to the more complex combinations that an attacker can assemble from several techniques at once.

> [!warning]+ Authorized lab only
>
> All demonstration of these threats must use an access point you own or an isolated wireless lab. Never target third-party networks, collect real credentials, or disrupt systems you do not control.

## 2. Threat family one: passive capture

Passive capture means listening to the air without transmitting. An observer in monitor mode can record beacons, probe requests, data frames, and handshakes. Because nothing is transmitted, passive capture is nearly impossible to detect. This is the foundation of many other attacks: an attacker first records traffic, then analyses it offline.

What can be learned from a passive capture depends heavily on the encryption and authentication in use. On an open network the entire IP packet is readable. On a WPA2 network the data payload is encrypted, but management frames, addresses, signal strengths, and traffic patterns remain visible. A captured four-way handshake provides enough material to test password guesses offline, as described in [[Handshake-Concepts]] and [[Wordlist-Based-Auditing]]. A strong password defeats that step, but the capture itself still succeeded.

The mitigation is strong encryption with a strong key, application-layer encryption for sensitive traffic, and physical containment to reduce how far the signal travels. These are part of [[Wireless-Defense-Linux]]. Detection is essentially impossible for the capture itself, so monitoring focuses on the active steps that sometimes accompany an attack, such as a forced deauthentication or an unexpected transmitter. This is a fundamental limitation, not a temporary gap in tooling.

## 3. Threat family two: impersonation

Impersonation attacks present a false network or a false client, with the goal of attracting connections or confusing the access point. A rogue access point is any unauthorised access point on the network, described in [[Rogue-Access-Points-Linux]]. An evil twin specifically copies the name of a legitimate network to attract clients, described in [[Evil-Twin-Linux]]. A client can connect to the attacker's radio, which then sits between the client and the real network or simply captures credentials.

The attack works because clients identify networks primarily by name and because Personal mode does not prove the access point's identity. Enterprise authentication with a validated server certificate is the strongest defense, described in [[802.1X-Linux]]. Detection compares observed BSSIDs, signal strengths, and RSN elements with an expected baseline, as described in [[Wireless-Monitoring]].

Impersonation can also target the client side. An attacker can send forged authentication or association frames pretending to be a client, which can confuse an access point or fill its association table. This is a denial-of-service variant. The general point is that the absence of authentication on management frames creates a broad attack surface.

## 4. Threat family three: denial of service

Denial-of-service attacks prevent legitimate users from using the network. The most common is deauthentication, where an attacker sends forged teardown frames to disconnect clients, described in [[Deauthentication-Linux]]. Because these frames are unauthenticated in the original standard, a client accepts them from any source that appears to be its access point. Jamming is another form, where an attacker transmits on the same channel to raise the noise floor and prevent successful reception, as discussed in [[Channels-Linux]].

The impact ranges from annoyance to a sustained outage. Deauthentication can also be a precursor to capturing a handshake, because each reconnect produces a fresh exchange. In an owned lab this is used deliberately to collect a capture, but it must never be done against third-party networks.

The mitigation is management frame protection, described in [[Wireless-Defense-Linux]], which authenticates deauthentication frames between associated parties. Physical containment and monitoring reduce the opportunity. A network that cannot enable management frame protection because of legacy clients remains exposed, which is a reason to retire such devices.

## 5. Threat family four: weak configuration

Many successful attacks exploit configuration rather than protocol flaws. Examples include a short pre-shared key, WPS left enabled, WPA or TKIP permitted for compatibility, a hidden SSID mistaken for security, and a guest network bridged to internal resources. Each of these is fixable without changing hardware. They are collected in the hardening checklist in [[Wireless-Defense-Linux]].

Weak configuration is attractive to an attacker because it requires no sophisticated tooling and often survives for years unnoticed. A long key defeats the offline attack described in [[Wordlist-Based-Auditing]] simply by making guessing impractical. Disabling WPS removes a shortcut that bypasses the key. Removing legacy modes removes downgrade paths. These controls are cheap and high value.

An audit of an owned access point should verify configuration from the beacon and the association, not from the administrator's intention. The RSN element reports the suites and capabilities actually in use, as described in [[Wireless-Encryption-Linux]]. This evidence-based approach is the standard expected in a professional report.

### 5.1 Threat summary

| Family | Example | Prerequisite | Main mitigation |
|---|---|---|---|
| Passive capture | Handshake recording | Monitor-mode adapter | Strong key and WPA3 |
| Impersonation | Evil twin | Injection-capable adapter | Certificate-based authentication |
| Denial of service | Deauthentication | Injection-capable adapter | Management frame protection |
| Weak configuration | Short key or WPS | Administrative access | Hardening checklist |

The table connects each family to a prerequisite and a mitigation. It is a map, not a substitute for the detailed notes linked from each row. In a report, the prerequisite column is especially useful because it shows how much capability an attacker needs and therefore how plausible a threat is for a given environment. A threat requiring only a monitor-mode adapter is more accessible than one requiring a privileged position on the wired network.

## 6. Practical: observing threats in a lab

A lab assessment follows a predictable order. First list the wireless environment with airodump-ng, identifying your own BSSID and channel as described in [[Airodump-ng]]. Then capture traffic and read the RSN element to identify the configuration. Next, observe the baseline of frame types and rates with tshark, as described in [[Capture-Analysis]]. Any deviation from the baseline is a candidate threat to investigate.

```bash
# Survey the lab environment
sudo airodump-ng wlan0mon

# Count frame types in a baseline capture
tshark -r baseline.cap -Y 'wlan.fc.type == 0' \
  -T fields -e wlan.fc.type_subtype | sort | uniq -c
```

The first command lists networks, and the second counts management frame subtypes. A large number of deauthentication frames in the baseline, compared with an expected near-zero count, is a signal worth investigating. Record the baseline for later comparison. See [[Wireless-Monitoring]] for the monitoring workflow.

```bash
# List BSSIDs advertising the lab SSID
tshark -r baseline.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid | sort -u
```

Replace the sample name with your own lab SSID. More than the expected BSSID suggests a second transmitter, which may be a neighbour with the same name or an impersonation attempt. Correlate with signal strength and timing before concluding an attack.

> [!tip]+ Baseline first
>
> Most wireless threat detection is comparison against a known-good baseline. Capture one on your own network before trying to identify anything suspicious. Without a baseline, normal behaviour looks like an attack.

## 7. Advanced: combining threats

Real attacks often combine families. An attacker may deauthenticate a client to force a new handshake, capture that handshake passively, recover the key offline, and then use the key to join the network and launch further attacks. Each step is simple; the chain is dangerous. Understanding the chain helps defenders break it at the cheapest point. Strong keys break the recovery step. Management frame protection breaks the forced reconnect step. Enterprise authentication breaks the shared key itself.

Another chain starts with an evil twin to collect credentials, then uses those credentials against other systems because users reuse passwords. The wireless attack is only the first step. This is why dummy credentials are mandatory in a lab and why multi-factor authentication matters in production. The identity implications belong in identity management material and in `03-Network-Security/Wireless-Security/`.

For an analyst, modelling chains is more useful than cataloguing isolated techniques. A report should describe the chain, identify which steps were observed, and recommend controls at the earliest practical step. This makes the remediation efficient and shows an understanding of how defenses interact. The detailed defense plan is in [[Wireless-Defense-Linux]].

Automation can support this by correlating events across captures. A script might note a deauthentication spike followed by a new handshake from the same client and flag the pair. Treat such a correlation as a lead, not proof, because a roaming client can produce a similar pattern. Validate with signal strength and source addresses as described in [[Capture-Analysis]].

## 8. Threat mechanisms in more depth

Passive capture works because radio signals propagate in all directions and a receiver can be tuned to the same channel without announcing itself. A monitor-mode interface delivers frames to userspace before normal filtering, which is why a tool can see management frames that a normal interface would discard, as described in [[Monitor-Mode]]. The capture tool writes frames to a file for later analysis. Nothing in the victim's network records this, which is why prevention is the only practical control.

Impersonation works because clients associate based on names and signal strength, and because the access point is not authenticated in Personal mode. An attacker broadcasts beacons with a copied SSID and a stronger signal, and clients prefer it. The attacker can then run a fake network that either forwards traffic to the real one or simply collects it. Enterprise authentication with a validated server certificate breaks this because a client rejects an access point that cannot present the correct certificate. See [[Evil-Twin-Linux]].

Denial of service through deauthentication works because the original 802.11 standard does not authenticate teardown frames. A forged frame carrying the legitimate access point's address as the source is accepted by the client, which disconnects and retries. Repeating this keeps the client off the network. Management frame protection adds an integrity check so the client rejects forged frames. The attack and its detection are described in [[Deauthentication-Linux]].

Weak configuration threats work because administrative choices determine the effective security. A short key, WPS, or a legacy cipher each creates a shortcut. These are the cheapest threats to fix and often the most valuable findings in an audit, because remediation needs no new hardware. The checklist in [[Wireless-Defense-Linux]] addresses each one directly.

## 9. Worked lab scenario

Build a baseline on your own lab access point. Capture for a short period with no client activity and record the frame type counts, the BSSIDs, and the RSN element. Then associate one client and capture again, noting the change in management and data frames. Next, in your own lab, use a forged deauthentication to disconnect the client and observe the resulting frames and the client's reconnect. Capture the new handshake and confirm it is distinct from the first because the nonces differ. This exercises three threat families in sequence and produces a timeline you can explain frame by frame.

Afterwards, restore normal operation and verify that the client reconnects. Then apply management frame protection if your hardware supports it and repeat the deauthentication test, observing that it no longer succeeds. Record the commands, the observed frames, and the result of each step without inventing output. Keep all activity inside your isolated lab with dummy credentials, and reduce transmit power so the signal does not reach third parties. This scenario turns the threat families from abstract categories into evidence you can reason about.

## 10. Common mistakes

A common mistake is treating encryption as a complete defense. It does not stop impersonation or denial of service, which is why the other families matter.

Another mistake is focusing on tools rather than mechanisms. The same attack can be performed by different tools, so understanding the frames is more durable than memorising commands.

A third mistake is claiming an attack was observed based on one anomalous frame. Build a baseline and correlate multiple signals before reporting a finding. A single deauthentication frame is normal; a sustained flood from an unexpected address is not.

A fourth mistake is ignoring neighbouring networks in the lab. Ordinary devices can share a name or a channel with your setup, so an unexplained BSSID is not automatically malicious. Reduce power and confirm ownership before escalating a finding.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Main page" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Security" — Wi-Fi Alliance, current. https://www.wi-fi.org/security. Accessed 2026-11-25.
