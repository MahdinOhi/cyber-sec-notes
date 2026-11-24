---
title: SSID
aliases:
  - Service Set Identifier
  - WiFi Network Name
tags:
  - wireless
  - ssid
  - identity
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSID

> [!info]+ Key idea
>
> The SSID is the human-readable name of a wireless network, but it is not an identity or a secret. Hiding it does not secure a network, and an attacker can copy it to build an evil twin.

## 1. Fundamentals: what the SSID is

SSID stands for Service Set Identifier. It is the name that appears when you look at the list of available WiFi networks, such as "HomeNetwork" or "LabAP". Technically it is a field of zero to thirty-two bytes carried in an information element inside beacon and probe frames. The access point includes it in beacons so clients can recognise the network, and a client includes it in a directed probe request when it is looking for a specific network. The frame structure is described in [[Wireless-Frames]].

The SSID answers the question "what network is this?" It does not answer "who owns this network?" or "is this network safe?" Those are different questions answered by other mechanisms: the BSSID identifies the specific access point, as explained in [[BSSID]], and authentication proves the network's identity, as explained in [[Wireless-Authentication-Linux]]. Confusing the SSID with an identity or a password is one of the most common misconceptions in wireless security.

The name is chosen by whoever configures the access point. It can contain letters, numbers, and most printable characters, up to thirty-two bytes. Because it is advertised in the clear, anyone within radio range can read it. It is also included in many protocol exchanges, so passive capture reveals it even when the network uses strong encryption. An auditor uses the SSID to label access points in a capture, as described in [[Airodump-ng]].

> [!warning]+ Authorized lab only
>
> Use your own network name for lab work. Do not copy the name of a third-party network for any purpose, because that can disrupt real users and may be illegal. An evil twin demonstration belongs only in an isolated lab.

## 2. A short history of the network name

The original 802.11 design treated the SSID as a simple label for a service set. It was never intended to be a security control. Early access points broadcast it in every beacon, and client operating systems displayed the list of names. When security became a concern, some vendors introduced the idea of hiding the name by sending a null or empty SSID in beacons. The client would then only connect if it already knew the name and included it in probe requests.

This feature was widely misunderstood. Vendors and users treated a hidden SSID as a security measure, and some documentation still implies that it is. The IEEE standard does not define hidden SSIDs as a security feature. In practice, hiding the name makes clients send the real name in probe requests, so a passive listener learns it as soon as a legitimate client connects. Security researchers have shown this repeatedly, and it is now a standard teaching point in wireless security. The correct defense is strong authentication and encryption, covered in [[Wireless-Encryption-Linux]] and [[Wireless-Defense-Linux]].

The term service set also produced related names. A basic service set is one access point and its clients, identified by a BSSID. An extended service set is several access points sharing one SSID. The SSID therefore identifies the network as a whole, while the BSSID identifies one radio. This distinction matters when several access points share a name, which is common in homes with mesh systems and in enterprises.

## 3. Technical internals: how the SSID travels

The SSID is carried in information element number zero, described in [[Wireless-Frames]]. The element has a one-byte ID, a one-byte length, and the name bytes. A beacon from an access point includes the element with the real name. A broadcast probe request from a client includes an empty SSID element, meaning "any network." A directed probe request includes the specific name.

When a client has previously connected to a network, it may send directed probe requests for that name as it moves. This is normal behaviour and is part of active scanning. It is also a privacy leak, because a listener can learn the names of networks the device has joined. Modern operating systems mitigate this by using randomised addresses during probing and by reducing unnecessary probes, but the underlying protocol behaviour remains.

The SSID is case-sensitive and is treated as a sequence of bytes rather than text by the protocol. Two names that look identical to a human can be different byte sequences, and a name that contains unusual characters can be displayed in surprising ways. This has led to confusing situations where a client connects to an unexpected network because the names looked the same. In an enterprise, using a distinctive name does not solve the underlying authentication problem; only cryptographic authentication does.

### 3.1 Beacon versus probe response

Both frames carry the same SSID element, but they serve different purposes. A beacon is a periodic announcement from the access point and is addressed to everyone. A probe response is a reply to a specific client request. In a capture you will often see a client send a directed probe and several access points reply with the same name, each with its own BSSID and signal strength. The client chooses one based on signal and capability, not on the name. This is why an evil twin with a stronger signal can attract clients even when the real network is present. See [[Evil-Twin-Linux]].

### 3.2 Multiple networks and the SSID list

Some access points broadcast more than one SSID by creating several virtual access points on one radio. Each virtual network has its own SSID and BSSID but shares the hardware. This is common for guest networks. Each beacon still carries one SSID element, so a capture will show multiple BSSIDs with different names from the same physical device. Identifying that they share hardware requires looking at signal strength and timing, which is a skill developed in [[BSSID-and-Client-Analysis]].

## 4. Practical: working with SSIDs on Linux

The following commands reveal SSIDs from a Linux machine. The first two use the normal managed interface, and the others use a monitor-mode interface prepared as described in [[Airmon-ng]].

```bash
# Scan for networks on a managed interface
sudo iw dev wlan0 scan | grep -E 'SSID|signal|BSSID'
```

The `iw dev wlan0 scan` command triggers a scan and prints access point information, including the SSID, signal strength, and BSSID. Filtering with grep keeps the output short. Scanning changes the radio briefly but does not associate with anything.

```bash
# Show access points detected by airodump-ng on the lab channel
sudo airodump-ng wlan0mon -c 6
```

Airodump-ng lists each detected network with its BSSID, power level, channel, and SSID. This is the primary tool for identifying the lab access point before a capture. See [[Airodump-ng]] for a full explanation of its columns.

```bash
# Extract distinct SSIDs from a saved capture
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.ssid | sort -u
```

This selects beacon frames and prints the SSID field, then sorts unique names. On a properly isolated lab it should show only your own network name. Additional names mean neighbouring networks are in range, and you should reduce power or improve isolation before continuing.

```bash
# Show probe requests and the names clients are asking for
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 4' \
  -T fields -e wlan.sa -e wlan.ssid | sort -u
```

Probe request frames have subtype 4. Listing the source address and requested name shows which clients are looking for which networks. An empty name is a broadcast probe. This output is useful for understanding client behaviour and for spotting a device that is repeatedly probing for a name you do not recognise.

> [!tip]+ Record the BSSID too
>
> When documenting a lab, record both the SSID and the BSSID. The name can be duplicated by an attacker, but the BSSID of your own access point is the address you expect to see. Comparing the two is the basis of evil twin detection.

## 5. Security analysis: what the SSID does and does not do

The SSID provides no confidentiality, no integrity, and no authentication. It is a label. Anyone can read it, and anyone can put the same label in a beacon they transmit. A network with a strong-looking name is not more secure than one with a simple name, and a network with a strange name is not necessarily compromised. Password strength comes from the key, not the name.

Hiding the SSID is a misconception that deserves explicit treatment. When the name is hidden, clients still send it in directed probe requests, and those requests are visible to any nearby receiver. An attacker can also send a deauthentication frame to force a client to reconnect, which makes it reveal the name. The hidden name therefore provides no protection against a determined observer and can make normal operation less reliable. The correct response is to leave the name visible and rely on WPA2 or WPA3 with a strong credential, as described in [[WPA2-Linux]] and [[WPA3-Linux]].

An SSID can be used for social engineering. A name such as "Free Airport WiFi" may attract connections, which is the first step of an evil twin attack. The defense is not to distrust names in general but to authenticate the network cryptographically. Enterprise 802.1X with server certificate validation gives clients a way to prove they are talking to the legitimate network, as explained in [[802.1X-Linux]].

From a detection standpoint, an unexpected SSID is not automatically malicious. Neighbours, guest networks, and mobile hotspots all appear. The meaningful signal is an SSID you own appearing with a BSSID you do not own. That combination is the hallmark of a rogue access point and is covered in [[Rogue-Access-Points-Linux]].

## 6. Advanced: naming at scale and privacy

Enterprises often use a consistent SSID across many access points so that clients can roam. This is the extended service set pattern. All access points advertise the same name, but each has a unique BSSID and runs its own beacon sequence. A client moves between them based on signal strength, and roaming depends on consistent security settings. If one access point is configured differently, clients can be exposed when they roam to it. This is a configuration problem rather than an SSID problem, but it shows why the name alone is not a security boundary.

Guest networks are another common pattern. A second SSID, often with client isolation, gives visitors internet access without access to internal resources. On Linux this is implemented with virtual access points in hostapd, described in [[Access-Points-Linux]]. The guest network should have its own credentials and should not share the pre-shared key of the main network, because a shared key would defeat the separation.

Privacy research has examined how SSIDs leak from devices. Probe requests, network lists in location services, and even DNS queries can reveal names a device has used. Defenses include randomised MAC addresses during probing, operating system settings that limit probe frequency, and avoiding sensitive information in names. None of these are access point controls; they are client-side measures, and an enterprise cannot force them on devices it does not manage.

Automation of SSID analysis is straightforward. A script can read a capture and produce a table of names, BSSIDs, and signal levels, then compare the BSSIDs against an expected list. Such a script is a building block for a monitoring system as described in [[Wireless-Monitoring]]. Always treat captured names as untrusted data and escape them before writing to logs or HTML, because a name can contain arbitrary bytes.

## 7. Worked lab scenario

Configure your lab access point with a distinctive SSID and record its BSSID. Connect one client and capture the beacons and probes. Confirm that the SSID appears in beacons and that the client sends directed probes for it. Next, enable the hidden SSID option on your own access point and repeat. Observe that the beacons now carry an empty name while the client's probes still carry the real one. This demonstrates why hiding is not security. Restore the visible name before continuing. Finally, configure a second virtual access point with a guest SSID and a different password, and confirm that two BSSIDs advertise two names from one radio. Record each observation with the command used.

## 8. Detecting a copied name

A practical monitoring task is to detect your own SSID advertised from a transmitter you do not expect. Start with a baseline: record the BSSIDs and signal strengths of your access points when everything is normal. Then, in a monitor-mode capture, filter for beacon frames whose SSID equals your network name and list their BSSIDs. Any address outside the baseline deserves investigation. Combine this with signal strength: a copied name appearing with a much stronger signal than your hardware can produce is a strong indicator of an evil twin.

```bash
# List BSSIDs advertising one specific lab SSID
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid | sort -u
```

Replace the sample name with your own lab SSID. The output is a set of addresses, not invented values. Compare each with the baseline you recorded. A single unexpected address may be a neighbouring network that happened to choose the same name, which is common with generic names, so do not conclude an attack from one observation. Correlate with timing, signal strength, and whether the unexpected transmitter responds to association attempts. The full detection method is in [[Rogue-Access-Points-Linux]].

This is also why choosing a distinctive name is mildly helpful, though not a security control. A unique name reduces false positives in monitoring. It does not stop an attacker who deliberately copies it, and it does not replace authentication. Treat naming hygiene as a small operational improvement, not a defense.

## 9. Common mistakes

A common mistake is treating a hidden SSID as a security control. It is not, and it can make client behaviour less predictable.

Another mistake is assuming that a familiar name proves the network is legitimate. Names are copied trivially, so authentication must do that job.

A third mistake is putting sensitive information in an SSID, such as a department name or a person's name. The name is broadcast to everyone in range and may be logged by clients and by public databases.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wi-Fi Alliance, "Understanding Wi-Fi Network Names" — Wi-Fi Alliance, current. https://www.wi-fi.org/. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- hostapd documentation, "hostapd.conf configuration file" — hostapd project, 2.x. https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
