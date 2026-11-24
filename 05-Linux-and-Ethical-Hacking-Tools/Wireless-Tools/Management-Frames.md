---
title: Management Frames
aliases:
  - 802.11 Management Frames
  - WiFi Management Frames
tags:
  - wireless
  - frames
  - management
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Management Frames

> [!info]+ Key idea
>
> Management frames build and maintain a wireless network: beacons announce it, probes find it, and authentication and association frames join it. Because they are normally unauthenticated, they are also the main tool for deauthentication and rogue access point attacks.

## 1. Fundamentals: the role of management frames

Management frames are the frames that make a wireless network exist. They do not carry user data. Instead they announce the network, let devices discover it, set up a connection, and tear it down. Without management frames, a station would have no way to learn that an access point is present or to ask to join it.

The IEEE 802.11 standard defines several management frame subtypes. The most important are the beacon, the probe request, the probe response, the authentication frame, the association request and response, the reassociation request and response, the disassociation frame, and the deauthentication frame. The general frame structure and the Frame Control field are described in [[Wireless-Frames]].

Management frames are sent in the clear in the original standard. This is a deliberate design choice from a time when wireless security was minimal. Because they are unencrypted, a passive listener can read them on any network regardless of the data encryption in use. Because they are unauthenticated, a transmitter can forge them. These two properties are the root of a large class of wireless attacks and are the reason management frame protection was added later, as covered in [[Wireless-Defense-Linux]].

For an auditor, management frames are the richest source of information. Network names, channels, supported data rates, security suites, and client addresses all come from them. Airodump-ng builds its display almost entirely from management frames, as described in [[Airodump-ng]].

> [!warning]+ Authorized lab only
>
> Send and capture management frames only toward an access point you own or an isolated wireless lab. Forging deauthentication or beacon frames against third-party networks is illegal and is outside the scope of this series.

## 2. The beacon frame

The beacon is the most visible management frame. The access point transmits it periodically, typically every 100 milliseconds, so that stations can find the network without sending anything. A beacon carries the network name in the SSID information element, the channel in the DS Parameter Set, supported rates, and the security suite in the RSN or vendor-specific element. The body structure is described in [[Wireless-Frames]].

Beacon timing is important. The interval is advertised in the beacon itself, measured in time units, where one time unit is 1024 microseconds. A typical value of 100 time units is about 102 milliseconds. Missing or irregular beacons can indicate a problem with the access point or interference. In an analysis capture, beacon gaps are easy to spot because the frame timestamps are regular.

The beacon also carries the timestamp and the BSSID. The timestamp lets stations synchronise, and the BSSID identifies the access point, as explained in [[BSSID]]. A station uses the BSSID, not the network name, to distinguish access points when several share one name.

A rogue access point is often detected by its beacons. If a beacon advertises your exact network name but a BSSID you do not recognise, or a signal strength that does not match your hardware, that is a strong signal of an evil twin. The attack is described in [[Evil-Twin-Linux]] and the category in [[Rogue-Access-Points-Linux]].

## 3. Probe request and probe response

A station that wants to find a network has two methods. It can listen for beacons passively, or it can actively send a probe request. A probe request may be broadcast with an empty SSID to ask "which networks are here," or it may name a specific network to ask "are you here." Stations that have previously connected to a network often send directed probe requests for that name, which is why a passive listener can learn the names of networks a device has joined before. This is a privacy issue and one reason modern operating systems use random addresses during probing.

An access point that matches the requested name replies with a probe response. The probe response has almost the same information elements as a beacon, because it serves the same discovery purpose. The difference is that it is a reply to a specific request rather than a periodic announcement.

Probe requests are useful in an authorized audit because they reveal which clients are looking for which networks. A client repeatedly probing for your lab network name is a normal sign of an active scan. A client probing for many unrelated names is a device in active scanning mode, which is common on phones. Airodump-ng displays probe requests in its client section when equipped with the right options.

> [!note]+ Privacy of probe requests
>
> Because probe requests can reveal past network names and because the source address may be a stable hardware address, they leak information about a device and its owner. Defense in depth includes using randomised addresses and avoiding unnecessary active probing. This is a client-side control, not something an access point can force.

## 4. Authentication and association

Joining a network is a two-step process in the MAC layer. First the station sends an authentication frame, and the access point replies. In an open network this is a formality with algorithm number zero. In a secured network the real cryptographic work happens after association in the four-way handshake, described in [[Four-Way-Handshake]].

Second the station sends an association request, which includes its capabilities and supported rates. The access point replies with an association response containing a status code and, on success, an association identifier. The association identifier, often shortened to AID, is a number the access point assigns to the station and is reused in the Duration or ID field of power-save frames.

Reassociation is the related process when a station moves from one access point to another within the same extended service set. The station sends a reassociation request to the new access point, which coordinates with the old one to forward any buffered traffic. Roaming depends on this and on consistent settings across access points.

The state machine that these frames drive is described in [[IEEE-802.11-Linux]]. Placing each observed frame on that state machine is the clearest way to understand a connection sequence in a capture.

## 5. Disassociation and deauthentication

Disassociation and deauthentication are the teardown frames. Disassociation breaks the association but leaves the authentication state. Deauthentication breaks the authentication state and forces the station to re-authenticate from the beginning. Both carry a reason code that explains the cause. A deauthentication frame is much more disruptive because it returns the station to the unauthenticated state.

The critical security fact is that these frames are not authenticated in the original standard. A station will accept a deauthentication frame that appears to come from its access point without any proof that the access point sent it. This allows an attacker to knock a client off the network repeatedly by sending forged frames. The attack is explained in detail in [[Deauthentication-Linux]].

Reason codes are one-byte values with defined meanings. Some are common in normal operation, such as "previous authentication no longer valid" and "deauthenticated because sending station is leaving the network." Others are reserved. A flood of frames using unusual reason codes is a detection clue. Note that a legitimate access point also uses ordinary reason codes, so reason code alone is not proof of an attack; combine it with source address and frame rate.

| Reason code | Meaning | Typical context |
|---|---|---|
| 1 | Unspecified reason | Generic teardown |
| 3 | Deauthenticated because sending station is leaving | Normal client shutdown or roaming |
| 4 | Disassociated due to inactivity | Idle timeout |
| 6 | Class 2 frame received from nonauthenticated station | Protocol error |
| 8 | Deauthenticated because sending station is leaving | Normal departure |
| 15 | Four-way handshake timeout | Failed key exchange |

A code of 6 or 15 appearing repeatedly points to a misconfigured client or an active interference attempt. A code of 1 is ambiguous and common in forged frames because the attacker does not need a specific cause. When building a detection rule, treat the combination of code, source address, and frame rate as the signal, not the code in isolation. The deauthentication note, [[Deauthentication-Linux]], develops this into a detection procedure.

The mitigation is management frame protection, also called 802.11w, which adds integrity checks to deauthentication and disassociation frames between associated stations and the access point. It is described in [[Wireless-Defense-Linux]] and its limits are important: not every device supports it, and it does not protect beacons or probe frames.

## 6. Technical internals: reading a management frame in a capture

A capture of an authorized lab network will show a predictable sequence. The table below maps what you see to what is happening.

| Observed frames | Meaning |
|---|---|
| Periodic beacons from one BSSID | An access point is advertising the network |
| Broadcast probe requests with empty SSID | A station is asking what networks exist |
| Directed probe response from an access point | A network answered a specific probe |
| Authentication request and response | A station began the MAC authentication step |
| Association request and response | A station joined the network and got an AID |
| Four EAPOL frames | The four-way handshake established keys |
| Repeated deauthentication from one source | A possible forged teardown attack |

The four EAPOL frames are not 802.11 management frames; they are data frames carrying the Extensible Authentication Protocol over LAN, which is the vehicle for the handshake. Confusing EAPOL with management frames is a common mistake. The handshake and its capture are explained in [[Four-Way-Handshake]] and [[Handshake-Concepts]].

```bash
# List management frame subtypes and their counts in a saved lab capture
tshark -r lab_capture-01.cap -Y 'wlan.fc.type == 0' -T fields -e wlan.fc.type_subtype | sort | uniq -c
```

The display filter `wlan.fc.type == 0` selects management frames. The field `wlan.fc.type_subtype` gives a combined number for type and subtype. Counting these values shows the mix of beacons, probes, and teardown frames. Use this as a baseline; a large jump in deauthentication frames compared with the baseline is suspicious.

```bash
# Extract all SSIDs advertised in beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' -T fields -e wlan.ssid | sort -u
```

This command prints the distinct network names advertised in beacons. On your lab it should show only your own network name. Additional names are neighbours, which is a reminder that you must reduce transmit power and isolate the lab so your analysis does not involve their traffic.

## 7. Security analysis: attack surface and detection

The attack surface of management frames is large because they are both readable and forgeable. An attacker can disrupt service with deauthentication, lure clients with a fake beacon, or learn network names from probes. None of these require knowing the encryption key, which is why they are attractive to attackers.

Prerequisites are modest: a monitor-mode adapter and injection support, both described in [[Monitor-Mode]] and [[Aireplay-ng]]. Impact ranges from annoyance to a full denial of service or credential capture through an evil twin. Detection requires a monitoring station that records the normal baseline of frame rates and source addresses, then alerts on deviations. This is the practice of [[Wireless-Monitoring]].

> [!important]+ Protected management frames are not universal
>
> Management frame protection authenticates a subset of management frames and only when both the access point and the station support it and negotiate it. Legacy devices can force a network to run without it. Always document which clients require legacy support before claiming the protection is active.

Remediation combines configuration and hardware choices. Enable WPA3 or WPA2 with management frame protection where possible, replace legacy devices that cannot support it, monitor for unexpected BSSIDs, and use authentication that proves the network identity rather than relying on the name. The full defense plan is in [[Wireless-Defense-Linux]].

## 8. Advanced: management frame protection internals

Management frame protection uses the same cryptographic integrity mechanism as data frames, applied to selected management frames. When negotiated, a station and access point exchange keys, and the protected frames carry an additional information element with a integrity check. Frames that lack it, or whose check fails, are discarded. The standard calls this the Management Frame Protection Capable and Management Frame Protection Required settings in the RSN information element.

Setting it to capable means the device supports protection but will associate without it if the other side does not. Setting it to required means the device refuses to associate unless protection is used. In an enterprise that wants real protection, required is the meaningful setting. A mixed fleet often forces capable, which leaves the network open to downgrade. Understanding this distinction is important when auditing a configuration.

A subtlety: management frame protection does not encrypt management frames. It adds integrity and replay protection, so an observer can still read them. This is why probe privacy is not improved by 802.11w. Privacy of management information requires different approaches, which is an active area of research and standardisation.

For automation, a script can parse captures and count protected versus unprotected deauthentication frames using tshark fields for the RSN capabilities and the protected flag. Such a script belongs in a lab and should treat all observations as untrusted data. Validate frame lengths and handle truncated captures gracefully.

Another advanced topic is beacon spoofing detection based on sequence numbers. Each access point increments a sequence number for frames it sends, so two beacons claiming the same BSSID but carrying unrelated sequence numbers suggest two transmitters impersonating one access point. Comparing the received signal strength of frames with the same BSSID can reveal an evil twin with a stronger transmitter. Neither signal is conclusive on its own, because retransmissions and roaming also affect these values, but together they are useful indicators. A monitoring system that records these values over time can flag changes that warrant investigation, which is the essence of [[Wireless-Monitoring]].

## 9. Common mistakes

A common mistake is calling EAPOL handshake frames management frames. They are data frames carrying an authentication protocol. Keeping the categories separate makes captures much easier to read.

Another mistake is assuming that hiding the network name stops probes or attacks. Hidden SSIDs do not provide security and can increase probing, as explained in [[SSID]].

A third mistake is treating any deauthentication frame as an attack. Access points send them legitimately. Look for unusual source addresses, improbable rates, and patterns that do not match normal operation.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11w-2009. https://standards.ieee.org/ieee/802.11/4449/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aireplay-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aireplay-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
