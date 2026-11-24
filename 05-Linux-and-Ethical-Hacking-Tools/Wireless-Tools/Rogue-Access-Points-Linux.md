---
title: Rogue Access Points on Linux
aliases:
  - Rogue AP
  - Unauthorized Access Point
tags:
  - wireless
  - threats
  - rogue-ap
  - defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Rogue Access Points on Linux

> [!info]+ Key idea
>
> A rogue access point is any access point you did not authorize. It may be a misconfigured device or a deliberate attack, and detection starts with comparing observed BSSIDs and signal strengths against a known baseline.

## 1. Fundamentals: what makes an access point rogue

A rogue access point is any wireless access point operating on a network without authorization. It can be an employee's personal router plugged into a wall socket, a forgotten device left in service, or a deliberate transmitter set up by an attacker. The defining property is not the technology but the lack of authorization, which means the device sits outside the inventory, the patching process, and the logging that make a network manageable. A rogue access point creates an unmanaged entry point into the network, which can bypass firewalls and monitoring that assume traffic passes through sanctioned equipment.

Rogue access points are a serious threat because they can be physically inside the perimeter. An employee device plugged into a switch may carry a weaker configuration than the official network, with no enterprise authentication and no logging. An attacker who reaches it can pivot into internal systems. A deliberate rogue can also attract clients and capture traffic. The distinction between accidental and malicious is important for remediation but not for detection: both appear as an unexpected transmitter.

The term evil twin describes a specific subtype that copies the name of a legitimate network, covered in [[Evil-Twin-Linux]], with the intent of attracting clients that trust the familiar name. A rogue access point with a unique name is still a rogue. The general threat family is described in [[Wireless-Threats]].

> [!warning]+ Authorized lab only
>
> Build and observe rogue access points only on equipment you own in an isolated lab. Never impersonate a third-party network or connect an unauthorised device to a network you do not control.

## 2. History and common causes

Rogue access points became common as WiFi equipment grew cheap and employees began bringing their own devices, often with good intentions but without any of the management that official equipment receives. A small router plugged into an office Ethernet port can create a wireless network that bypasses the organisation's controls. Surveys repeatedly find such devices in corporate environments, often installed for convenience rather than malice. The risk exists even when the device has a strong password, because it is not managed, patched, or logged like official equipment.

A second cause is misconfiguration. An access point accidentally left in setup mode, a device with factory defaults, or a replacement unit that was never removed can all appear as rogues. These are not attackers but have the same effect: an unmanaged radio that clients may join. The remediation differs, but detection is the same.

A third cause is deliberate attack. An attacker with physical or nearby access can place a device that mimics a legitimate network or creates an attractive open one, relying on users to connect without checking the network's identity. The attacker's goal may be credential capture, traffic interception, or a foothold into the wired network. The defense must therefore handle both benign and hostile cases.

## 3. Technical internals: how a rogue appears in a capture

A rogue access point sends beacons like any other access point, so it appears in a normal survey and can be identified only by comparing its attributes with the expected inventory. Each beacon carries an SSID, a BSSID, a channel, and an RSN element describing its security, as described in [[Management-Frames]] and [[Wireless-Frames]]. Detection compares these values with an expected list. A beacon with an SSID you recognise but a BSSID you do not, or a BSSID you expect but on a channel you did not configure, is a candidate rogue.

Signal strength is a powerful clue that turns a list of addresses into a physical investigation. A rogue placed inside a space usually presents a different signal pattern from the official access points, because its location, antenna, and power setting differ. Monitoring systems record this value from radiotap headers over time so that changes are visible. A rogue placed inside a building often has a different signal pattern from the official access points, because its location and antenna differ. Comparing the signal strength reported in radiotap headers across a survey helps locate the device. Wireshark and tshark expose this through radiotap signal fields, described in [[Packet-Capture-Wireless]]. A device with unusually strong signal may be close to the sensor, which guides physical investigation.

Wired-side clues matter as well, because a rogue device that is actually connected to the network leaves traces on the wired infrastructure even when its radio is quiet. A switch port coming up, a new DHCP lease, and unfamiliar ARP traffic are all observable events that can be correlated with the wireless observation. A rogue plugged into the network generates switch port activity, DHCP requests, and ARP traffic that may not match an approved device. Network access control using 802.1X, described in [[802.1X-Linux]], can prevent an unauthorised device from gaining network access even if its radio is active. Combining wireless and wired evidence is the most reliable approach.

### 3.1 Detection indicators

| Indicator | Benign cause | Malicious cause |
|---|---|---|
| Unknown BSSID with known SSID | Neighbour with same name | Evil twin |
| Unexpected channel for a BSSID | DFS change or misconfiguration | Deliberate channel choice |
| Strong signal from unexpected location | New official access point | Device placed near a sensor |
| Open network with corporate name | Misconfigured device | Attraction attack |

None of these is conclusive alone. The table is a set of leads to investigate, not a set of automatic alerts. Correlating several indicators reduces false positives. See [[Wireless-Monitoring]] for the baseline method.

## 4. Practical: detecting a rogue in a lab

The following commands survey the lab environment and list the BSSIDs advertising your network name. They assume a monitor-mode interface prepared as described in [[Airmon-ng]].

```bash
# Survey the environment briefly
sudo timeout 25 airodump-ng wlan0mon
```

Record the BSSID, channel, and signal strength of your own access point. Then list every BSSID advertising your SSID from a saved capture:

```bash
tshark -r baseline.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid -e radiotap.dbm_ant_signal | sort -u
```

Replace the sample name with your own lab SSID. The output shows addresses and signal strengths, not invented values. Compare with the expected BSSID. An unknown address is a candidate to investigate, which may simply be a neighbour with the same name. Confirm ownership physically before calling it a rogue.

```bash
# Compare RSN elements for beacons with the same SSID
tshark -r baseline.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid -e wlan.rsn.akms.type -e wlan.rsn.pairwise
```

A copied name with a different security suite is a stronger signal of a deliberate rogue, because the legitimate network has a known configuration. In a lab you can build a second access point with the same name but weaker security and observe exactly this difference.

> [!tip]+ Baseline first
>
> Record the expected BSSIDs, channels, and RSN elements of your own access points before looking for rogues. Without that baseline, every neighbouring network looks suspicious.

## 5. Security analysis: impact and mitigation

A rogue access point can expose internal resources, capture client traffic, and bypass monitoring, because it creates a path that the organisation's network controls were never designed to govern. Its presence undermines the assumption that every wireless entry point is managed and observable. Its impact depends on where it is connected and how clients use it. A device plugged into an internal switch is more dangerous than one broadcasting in isolation, because it offers a path into protected systems. An evil twin can capture credentials even without a wired connection. The attack surface is therefore both radio and wired.

The primary mitigation is 802.1X port-based control on the wired side, which refuses network access to a device that cannot authenticate regardless of where it is plugged in, described in [[802.1X-Linux]], which prevents an unauthorised device from gaining network access. On the wireless side, use enterprise authentication so clients reject networks that cannot prove their identity, as described in [[Wireless-Authentication-Linux]]. Management frame protection reduces denial-of-service variants. A regular survey finds unexpected transmitters by comparing the air against the expected inventory, as described in [[Wireless-Monitoring]], and this is the only reliable way to catch a device that was installed without going through a change process.

An owned lab should apply the same discipline. Keep a written inventory of your access points with BSSIDs, channels, and security settings, and verify it after any change. This is the habit that makes detection possible. The broader defence programme is in [[Wireless-Defense-Linux]].

## 6. Advanced: wired-wireless correlation

Effective rogue detection correlates frames from the air with events on the wired network. A new BSSID appearing at the same time as a new DHCP lease and switch port activity is a much stronger signal than either alone. In an enterprise this requires integrating wireless sensors with DHCP logs and switch management. The data sources are different, but the principle is the same: compare observed state with an authorised inventory.

Location is another advanced topic. Multiple sensors can estimate a transmitter's position from signal strength and time difference of arrival. This turns an alert into a physical location that a responder can visit. In a lab with one sensor, you can approximate location by walking with a client and watching signal strength, as described in [[Access-Points-Linux]]. Record the result as an estimate, not a precise measurement.

Automation can collect beacon data on all channels and compare it with an expected set. A script should filter by SSID and BSSID, validate the fields, and produce a difference report. Treat all values as untrusted and avoid converting addresses to integers unless a comparison requires it. The output belongs in a monitoring workflow as described in [[Wireless-Monitoring]].

## 7. Worked lab scenario

Configure your owned lab access point and record its BSSID, channel, and RSN element. Set up a second access point you own with the same SSID but a different BSSID and weaker security, placing it in the lab at low power. Survey with airodump-ng and confirm that two BSSIDs advertise the name. Use tshark to compare the RSN elements and signal strengths. Then associate a test client and observe which network it chooses, noting that signal strength often decides. Record each observation with commands and actual values, never invented output. Afterwards, apply enterprise-style authentication if available and confirm the client rejects the weaker network, then remove the second access point and verify the baseline returns to normal.

## 8. Building a rogue lab safely

A lab that studies rogues must be isolated. Use two access points you own, both connected only to a host-only network such as 192.168.56.0/24, and set low transmit power so the signals stay in one room. Do not connect either device to a network with real users, and do not choose a name that belongs to any real organisation. Use dummy credentials exclusively. Snapshot the configuration before the exercise so that cleanup is reliable. These constraints are what make the exercise legitimate rather than an attack on someone else.

Within those limits you can reproduce the full lifecycle of a rogue. First, bring up the unauthorised device and observe how quickly a test client associates to it based on signal strength. Second, capture the beacons and record the differences in BSSID, channel, and RSN element from the authorised device. Third, apply an 802.1X configuration with a validated server certificate and observe that the client refuses the unauthorised device. Fourth, remove the device and confirm that the monitoring baseline returns to normal. Each step produces evidence that can be recorded in a report.

This lifecycle mirrors the real incident response process: detect, identify, contain, and remove. Practising it in a lab teaches both the offensive mechanism and the defensive response. It also makes clear why a written inventory matters. Without a record of the expected BSSIDs and channels, the first step of detection is impossible, and the responder has nothing to compare against.

## 9. Rogue access points versus evil twins

The two terms are related but not interchangeable. A rogue access point is unauthorised, regardless of its name. An evil twin is a rogue that specifically imitates a legitimate network's name to attract clients, as described in [[Evil-Twin-Linux]]. All evil twins are rogues, but not all rogues are evil twins. A personal router broadcasting a unique name is a rogue; a device broadcasting the corporate name is an evil twin.

The distinction matters for detection and remediation. A rogue with a unique name is found by comparing BSSIDs and physical inventory. An evil twin requires comparing names, BSSIDs, signal strengths, and RSN elements, because the attacker deliberately copies the visible identity. The defense also differs: a unique-name rogue is often an administrative problem, while an evil twin is usually a hostile act that calls for credential revocation and incident response.

In a lab you can demonstrate both cases with one spare access point. First broadcast a unique name and observe the rogue detection method. Then change the name to match your authorised network and observe how the detection logic shifts to comparing BSSIDs and signal strengths. Record both observations. This comparison makes the terminology precise and prevents the common error of using the words as synonyms.

## 10. Common mistakes

A common mistake is treating every unknown BSSID as malicious. Neighbours and guest networks are common, so confirm ownership before escalating.

Another mistake is relying on the SSID as the identifier. Names are copied trivially, as described in [[SSID]], so BSSID and signal strength are more useful.

A third mistake is ignoring the wired side. A rogue that cannot reach internal resources is much less dangerous than one plugged into a switch, which is why port-based access control is a core mitigation.

A fourth mistake is treating a rogue as purely technical. A full response includes finding who installed it and why, because an accidental device and a hostile device require very different follow-up.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" and "IEEE 802.11" dissector references — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Security" — Wi-Fi Alliance, current. https://www.wi-fi.org/security. Accessed 2026-11-25.
- IEEE Standard for Local and Metropolitan Area Networks, "Port-Based Network Access Control," IEEE 802.1X-2020. https://standards.ieee.org/ieee/802.1X/6795/. Accessed 2026-11-25.
