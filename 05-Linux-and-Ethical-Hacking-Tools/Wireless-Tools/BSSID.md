---
title: BSSID
aliases:
  - Basic Service Set Identifier
  - Access Point MAC Address
tags:
  - wireless
  - bssid
  - addressing
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BSSID

> [!info]+ Key idea
>
> The BSSID is the unique address of one access point's radio, and it is the value that actually distinguishes networks in a capture. Two access points can share a name but never a BSSID, which makes the BSSID essential for detecting an evil twin.

## 1. Fundamentals: what a BSSID is

BSSID stands for Basic Service Set Identifier. In an infrastructure network it is the MAC address of the access point's wireless interface, a forty-eight-bit value written in hexadecimal, such as 00:11:22:33:44:55. It identifies one basic service set, which is one access point and the clients associated with it. Every beacon frame carries the BSSID, and the address appears in data frames according to the direction rules described in [[Wireless-Frames]].

The BSSID answers "which access point is this?" not "what network is this?" That second question is answered by the SSID, explained in [[SSID]]. The distinction matters because several access points can advertise the same SSID to form one extended service set. Each still has a different BSSID. A capture therefore shows many BSSIDs with one name, and an auditor must track them individually.

The BSSID is normally derived from the hardware address of the wireless interface. Some access points allow it to be changed, and virtual access points generate separate BSSIDs from one radio. This means a single physical device can present several BSSIDs, one per virtual network. That is how guest networks coexist with primary networks, as described in [[Access-Points-Linux]].

Because the BSSID is a link-layer address, it is visible in every management frame and is never encrypted. An observer can collect BSSIDs passively from anywhere within range. This is why the BSSID is a reliable label in a capture and why it is the value airodump-ng uses to separate access points. See [[Airodump-ng]].

> [!warning]+ Authorized lab only
>
> Track and analyse BSSIDs only in your own lab. Do not impersonate the BSSID of a third-party access point or use it to redirect clients. An evil twin demonstration must use your own equipment and network name.

## 2. History and naming

The term basic service set comes from the original 802.11 specification, where it described the smallest group of communicating stations. An independent basic service set is an ad hoc network without an access point, and in that case the BSSID is a randomly generated address. An infrastructure basic service set has an access point, and its BSSID is that access point's MAC address. An extended service set is a collection of basic service sets sharing one SSID, connected by a distribution system.

Understanding these terms helps when reading documentation. Airodump-ng columns and Wireshark fields use the word BSSID consistently, so knowing that it means the access point radio removes ambiguity. The related concept of a service set identifier is a label, while the BSSID is a hardware-like address. Confusing them leads to errors such as trying to block a client by filtering the SSID, which does not work.

The BSSID is sometimes called the access point MAC address or the transmitter address of the access point. Those names are accurate in infrastructure mode but can be misleading in other frame directions, because the 802.11 header has up to four address fields. Always read the To DS and From DS bits before deciding which address field holds the BSSID, as explained in [[Wireless-Frames]].

## 3. Technical internals: where the BSSID appears

The BSSID appears in several places, and each is useful in analysis.

In beacon and probe response frames, the BSSID is the transmitter address, which is Address 2. It is also commonly repeated as Address 3. Wireshark displays it as `wlan.bssid`.

In data frames from a station to the access point, the To DS bit is set and the BSSID is Address 1, the receiver. In data frames from the access point to a station, the From DS bit is set and the BSSID is Address 2, the transmitter. The table in [[Data-Frames]] shows the full mapping.

In association and authentication frames, the BSSID identifies the access point the client is talking to. Watching the BSSID change across a capture reveals roaming, where a client moves from one access point to another.

### 3.1 BSSID and virtual access points

A physical access point can host several logical networks. Hostapd implements this with multiple interface names, each with its own BSSID derived from the radio's address or configured explicitly. Each virtual access point sends its own beacons with its own SSID and security settings. In a capture they appear as separate BSSIDs with similar timing and nearly identical signal strength, which is a clue that they share hardware.

This has a security implication. A guest network and a primary network on the same radio share the same physical medium and the same transmit power. If the guest network is poorly secured, an attacker can associate to it and be physically close to primary-network traffic. Client isolation and separate credentials are therefore important, as discussed in [[Wireless-Defense-Linux]].

### 3.2 BSSID filtering in a capture

Airodump-ng can focus on a single BSSID with the `--bssid` option, which reduces noise from neighbouring networks. This is the practical way to capture only your lab access point. Tshark can filter on the BSSID field to extract frames for one network from a larger capture. Both techniques are used in [[BSSID-and-Client-Analysis]] and [[Capture-Quality]].

```bash
# Capture only frames for the lab access point
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_bssid
```

The placeholder address shown here must be replaced with your own access point's BSSID. It is written as a sample value, not as observed output. The `-c 6` option locks the channel to match the access point.

## 4. Practical: finding and using the BSSID on Linux

The first step in any lab capture is identifying the target access point by its BSSID. The following commands do this from a normal interface and from a monitor-mode interface.

```bash
# Show the BSSID of the network you are currently associated to
iw dev wlan0 link

# Scan and list BSSIDs with signal strengths
sudo iw dev wlan0 scan | grep -E 'BSS |SSID|signal'
```

The `iw dev wlan0 link` command prints the connected access point's MAC address, which is its BSSID. The scan command lists detected access points with their addresses, names, and signal levels. Identifying your own device by both name and address avoids accidentally analysing a neighbour.

```bash
# Prepare monitor mode and list networks
sudo airmon-ng start wlan0
sudo airodump-ng wlan0mon -c 6
```

The airodump-ng display shows the BSSID in the first column, followed by power, channel, and SSID. Record the exact BSSID of your lab access point before proceeding. All later captures should be filtered to this value.

```bash
# Count frames per BSSID in a saved capture
tshark -r lab_capture-01.cap -T fields -e wlan.bssid | sort | uniq -c | sort -rn
```

This extracts the BSSID from every frame and counts occurrences. The busiest BSSID is usually the access point you were capturing. If several BSSIDs appear with one SSID, you are seeing multiple physical access points or virtual networks. If a BSSID you do not recognise advertises your lab SSID, investigate as described in [[Rogue-Access-Points-Linux]].

> [!tip]+ Use the address, not the name, as the identifier
>
> Network names are easy to copy. The BSSID of your own access point is the value you can verify physically. Build detection rules around expected BSSIDs and expected signal levels, not around names alone.

## 5. Security analysis: why the BSSID matters

The BSSID is central to detecting rogue access points and evil twins. A rogue access point that copies your SSID cannot copy your access point's BSSID without using the same address, and even then its signal strength and timing will differ. A monitoring system that knows the expected BSSIDs for each name can flag a name appearing with an unexpected address. This is the practical detection method described in [[Wireless-Monitoring]] and [[Wireless-Defense-Linux]].

However, the BSSID is not a strong identity by itself. It is stored in the access point configuration and can often be changed. An attacker can clone the BSSID of your access point and transmit from a stronger radio. Clients cannot tell the difference from the address alone. Only cryptographic authentication, such as 802.1X with certificate validation, lets a client prove that the access point is legitimate. See [[802.1X-Linux]] and [[Evil-Twin-Linux]].

Another issue is address randomisation. Some client operating systems use random addresses when probing, but access points do not randomise their BSSIDs because clients need a stable value. This makes access point BSSIDs relatively stable and useful for tracking over time, which is helpful for defense but also means an observer can track access points. For a lab, keep a record of your access point's BSSID as part of the baseline.

The BSSID also matters for deauthentication. A legitimate deauthentication frame comes from the BSSID of the current access point or from the client's own address. A frame from a different BSSID is suspicious. Combining this check with frame rate and reason codes is the basis of the detection procedure in [[Deauthentication-Linux]].

## 6. Advanced: BSSID colouring and dense networks

Modern standards introduced a feature sometimes called BSS colouring. It assigns a colour value to each basic service set so that devices can distinguish overlapping networks on the same channel and ignore traffic from a different colour when deciding whether the medium is busy. This improves performance in dense environments such as apartment blocks. For an analyst, the colour is an extra field in the header, and two networks with the same SSID but different colours are still distinct BSSIDs.

Dense environments create analysis challenges. A single capture can contain dozens of BSSIDs on one channel, and a client may roam between several. Filtering by BSSID is therefore essential before deeper analysis. Start by identifying the BSSID of your own access point, then filter all subsequent work to it. This prevents the common mistake of attributing a neighbour's frames to your network.

For automation, a script can maintain an expected set of BSSIDs and compare it with the set observed in a capture. Differences are candidates for investigation. Such a script belongs in the monitoring workflow described in [[Wireless-Monitoring]]. Treat addresses as strings, validate their format, and avoid converting them to integers unless a numeric comparison is required.

## 7. Worked lab scenario

Record the BSSID of your lab access point using `iw dev wlan0 link` while associated. Start a monitor-mode capture and confirm that the same BSSID appears in beacons and in data frames from a connected client. Now configure a second virtual access point on the same radio with a different SSID and confirm that a second BSSID appears, with similar signal strength. This shows that one physical device can host several logical networks. Finally, use airodump-ng with the `--bssid` option to capture only the original network and verify that frames for the second network are excluded. Each observation should be recorded with the exact command and the values you saw, never with invented output.

## 8. BSSID, SSID, and channel as a three-part label

In practice an auditor identifies a wireless network using three values together: the SSID, the BSSID, and the channel. The SSID tells you the name, the BSSID tells you which radio, and the channel tells you where in the spectrum it is operating. A single value is ambiguous. A name can be copied, a channel is shared by many networks, and a BSSID can be cloned. Together they form a much more reliable label, and any change in one of them is worth noting.

Consider a lab with one access point on channel 6. Your baseline records its name, BSSID, and channel. During monitoring you see a beacon with the same name and BSSID but on channel 1. That combination is impossible for a single radio at one moment, so it suggests either a misconfigured second device or an attacker. You see the same signal strength pattern only if the transmitter is in the same place, which is another clue. Recording all three values is therefore a simple but powerful baseline practice.

The airodump-ng display provides all three values in one row, which is why it is the standard tool for initial surveying. When you filter a capture, filter on the BSSID first and the channel second. Filtering on the SSID alone can include an attacker's beacon, which is exactly the traffic you want to examine separately rather than mix into your baseline. The workflow is described in [[Wireless-Channel-Selection]] and [[BSSID-and-Client-Analysis]].

## 9. BSSID randomisation and client privacy

It is worth contrasting access point and client behaviour. Client devices increasingly use random MAC addresses when probing, so the source address of a probe request may change over time. This protects the device from being tracked by listeners. Access points do not do this, because clients need a stable address to associate and reconnect. As a result, BSSIDs remain stable while client addresses may not. An analyst who tracks clients by MAC address alone can be misled by randomisation, especially on modern phones and laptops.

This asymmetry affects detection of evil twins. A clone of your access point may use your exact BSSID, so the address alone cannot prove legitimacy. It may also use a different address while copying the name. A monitoring system should therefore look at the combination of name, address, channel, signal strength, and timing rather than any single field. It should also tolerate client address changes and focus on the access point side of the exchange. These ideas are expanded in [[Wireless-Monitoring]] and [[Wireless-Defense-Linux]].

For a lab, randomisation is rarely an issue because you control the clients. Still, when documenting a capture, note that a changing client address is expected behaviour and not evidence of an attack. Keep the access point BSSID as the stable anchor around which the analysis is organised.

## 10. Common mistakes

A common mistake is treating the SSID as the unique identifier of a network. It is not; multiple access points and multiple virtual networks can share one name.

Another mistake is reading an address field without checking the frame direction. The BSSID moves between Address 1 and Address 2 depending on the DS bits, as explained in [[Wireless-Frames]].

A third mistake is assuming that a BSSID proves identity. It is a configurable address, and an attacker can clone it. Cryptographic authentication is the only reliable proof.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- hostapd documentation, "hostapd.conf configuration file" — hostapd project, 2.x. https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
