---
title: Evil Twin on Linux
aliases:
  - Evil Twin Access Point
  - WiFi Impersonation
tags:
  - wireless
  - threats
  - evil-twin
  - defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Evil Twin on Linux

> [!info]+ Key idea
>
> An evil twin is a rogue access point that copies a legitimate network's name to attract clients. It works because clients trust names and because Personal mode does not prove the network's identity.

## 1. Fundamentals: what an evil twin is

An evil twin is a wireless access point that impersonates a legitimate network by broadcasting the same network name. The attacker's goal is to make nearby clients connect to the attacker's radio instead of the real one, so that their traffic passes through a device the attacker controls. Once a client connects, the attacker can read unencrypted traffic, capture authentication exchanges, or relay the client's traffic to the real network while observing it. The attack is a form of impersonation within the rogue access point family, described in [[Rogue-Access-Points-Linux]].

The attack succeeds for two reasons. First, client devices identify networks primarily by their SSID, which is a name anyone can copy, as described in [[SSID]]. Second, in WPA2-Personal the handshake proves that both sides know the shared key but does not prove the access point's identity, as explained in [[Wireless-Authentication-Linux]]. Anyone who knows the password can impersonate the network. A stronger signal makes the fake more attractive than the real access point, because clients often choose the strongest network with a familiar name.

Evil twins are especially effective in places where users expect many networks with familiar names, such as airports and cafes, but the technique applies anywhere. The defense is cryptographic network identity: enterprise authentication with a validated server certificate, described in [[802.1X-Linux]], which a fake access point cannot satisfy.

> [!warning]+ Authorized lab only
>
> Demonstrate an evil twin only with access points you own in an isolated lab. Never copy the name of a real network or attempt to attract real clients.

## 2. History and why the name matters

The term evil twin became popular as WiFi security researchers demonstrated how easily a device could impersonate a hotspot. Tools made it simple to broadcast a chosen name with a stronger signal, and experiments showed that users rarely verify the network beyond its name. The attack did not require breaking encryption; it exploited the trust users place in a familiar label. This is an important lesson: the weakest link is often identity, not cryptography.

Early evil twins were used against open networks to capture credentials from applications that lacked encryption. As WPA2-Personal became common, the attack adapted: an attacker who knows the pre-shared key can set up a fake access point with the same name and key, and clients will associate without suspicion. This is possible because the key is shared among all users. Enterprise networks with certificate validation are much harder to impersonate, which is why they are recommended where the stakes are higher.

The history also explains why hiding the SSID does not help. A hidden network still reveals its name in probe requests from legitimate clients, as described in [[SSID]]. An attacker can learn the name passively and then broadcast it. Hidden names therefore provide no protection against an evil twin.

## 3. Technical internals: how the attack works

The attacker configures a device to act as an access point with the victim network's SSID, a chosen channel, and a compatible security suite. The attacker broadcasts beacons with this name, described in [[Management-Frames]]. Clients that have previously used the network send directed probe requests for that name, and both the real access point and the fake one respond. The client usually selects the response with the stronger signal, so the attacker positions the fake device closer or uses higher power within the lab.

Once the client associates, the attacker can take one of two paths. In a simple capture setup, the fake network accepts the connection and the attacker records whatever the client sends, which may include credentials typed into a captive portal. In a relay setup, the fake access point forwards traffic to the real network, so the client appears to function normally while the attacker observes or modifies the traffic. The relay is more complex but harder for the user to notice.

In a WPA2-Personal evil twin, the attacker must know the pre-shared key to complete the handshake with the client. If they do not, the client will fail to associate with the fake network. This is why the attack is practical on networks whose password has been shared widely or obtained by another means, such as the offline recovery described in [[Wordlist-Based-Auditing]]. In a WPA3-SAE network, the exchange also resists impersonation by an attacker who does not know the password, as described in [[SAE]].

### 3.1 Why stronger signals win

Clients generally prefer an access point with a stronger signal when several advertise the same name. An attacker can exploit this by placing the fake device closer to the target or using higher transmit power. In a lab you can demonstrate this by placing your second access point near the client and observing which BSSID it associates with. The received signal strength is reported by `iw dev wlan0 link`, which makes the choice visible. This is a physical property of the airwaves, not a flaw in a particular product.

### 3.2 Beacon differences

Even when the name matches, the fake access point's beacons differ in BSSID, channel, timing, and RSN element. The BSSID is normally the attacker's hardware address, and the security suite may differ if the attacker cannot match the original exactly, as described in [[Wireless-Encryption-Linux]]. These differences are the basis of detection. A monitoring system that knows the expected BSSID and RSN configuration can flag a beacon with the same name but different attributes, as described in [[Wireless-Monitoring]].

## 4. Practical: detecting an evil twin in a lab

The following commands identify two access points advertising one name. They assume an owned lab network and a monitor-mode interface.

```bash
# Survey the environment
sudo timeout 25 airodump-ng wlan0mon
```

Note the BSSID, channel, power, and security suite of each network advertising your lab name. Two entries with the same name but different BSSIDs mean either a second virtual access point or an impersonation. In your lab you know which devices you configured, so you can tell the difference.

```bash
# List BSSIDs and signal strength for one SSID
tshark -r baseline.cap -Y 'wlan.fc.type_subtype == 8 && wlan.ssid == "LabAP"' \
  -T fields -e wlan.bssid -e radiotap.dbm_ant_signal -e wlan.rsn.akms.type | sort -u
```

Replace the sample name with your own. The output shows addresses, signal strengths, and authentication suites. A stronger signal from an unexpected BSSID is the classic evil twin signature. A different authentication suite is an even stronger indicator, because the legitimate network has a known configuration.

```bash
# Show which BSSID a client is associated with
iw dev wlan0 link
```

This reports the BSSID of the access point your client is actually using. If it differs from the expected address, the client has associated with another radio. In a lab this is a controlled observation; in production it would trigger an investigation. See [[BSSID-and-Client-Analysis]] for deeper client analysis.

> [!tip]+ Compare four values
>
> An evil twin is best detected by comparing SSID, BSSID, signal strength, and RSN element together. A single value is ambiguous, but the combination is strong evidence.

## 5. Security analysis: impact and defenses

The impact of an evil twin includes credential capture, traffic interception, and man-in-the-middle positioning. Even if data is encrypted to the fake access point, the attacker terminates that encryption and can read the traffic before forwarding it. Application-layer encryption such as HTTPS still protects the content, but metadata and any unencrypted protocols are exposed. In an enterprise, captured credentials may be reused against other systems, which is why dummy credentials are mandatory in a lab.

The strongest defense is mutual authentication with certificates through 802.1X, described in [[802.1X-Linux]]. A client that validates the server certificate rejects an access point that cannot present the correct one. WPA3-Enterprise strengthens this further, as described in [[WPA3-Linux]]. In Personal mode, use a long key and accept that network identity cannot be proven; users should be educated not to trust names alone. Management frame protection helps against the denial-of-service variant but does not prove identity by itself.

Detection compares observed beacons with the expected inventory and alerts on matching names with unexpected addresses or suites, as described in [[Wireless-Monitoring]]. Physical investigation locates the transmitter. The full defense programme is in [[Wireless-Defense-Linux]].

## 6. Advanced: relay setups and detection difficulty

A relay evil twin is harder to detect because the client's traffic continues to work. The attacker uses two wireless interfaces, one posing as the access point and one connected to the real network, and bridges them. From the client's perspective the connection behaves normally, though latency may increase. Detecting this requires looking at the radio side: an unexpected BSSID with the familiar name, changes in signal strength, and differences in beacon timing are the signals. A client that reports an unexpected BSSID is also strong evidence.

Another advanced aspect is that a client may probe for networks it has used before, revealing the names an attacker should copy, as described in [[SSID]]. Modern operating systems mitigate this with randomised addresses and reduced probing, but the underlying behaviour remains. This is a client-side privacy issue that an access point cannot fix. In an enterprise, managed devices can be configured to connect only to networks with specific certificates, which removes the user's ability to choose a lookalike.

Monitoring at scale uses sensors on all channels and bands, comparing observed beacons with an authorised list. A sensor that only covers 2.4 GHz will miss a twin in the 6 GHz band, as discussed in [[Frequency-Bands-Linux]]. Coverage is therefore a hardware planning decision. A script can parse beacon data and produce differences, but it must validate fields and treat parsed values as untrusted, as described in [[Capture-Analysis]].

## 7. Worked lab scenario

Configure your authorised lab access point with a distinctive name and record its BSSID, channel, and RSN element. Configure a second access point you own with the same name, a different BSSID, and low power near a test client. Capture the beacons and confirm that two BSSIDs advertise the name with different signal strengths. Associate the client and confirm which BSSID it chose using `iw dev wlan0 link`. Then enable enterprise authentication with a validated certificate if your hardware supports it and confirm the client rejects the impersonating device. Record every observation with commands and actual values, never invented output. Remove the second access point afterwards and verify the baseline returns to normal. Keep all credentials as dummy values and all equipment inside the isolated lab.

## 8. Why users choose the wrong network

The human side of an evil twin deserves attention because the technical control is often bypassed by a user decision. When a device shows two networks with the same name, most people pick the one with stronger signal or simply the first in the list. They rarely inspect the BSSID, which is not shown in normal user interfaces, and they cannot see the RSN element at all. An attacker does not need to defeat encryption if the user connects to the wrong radio. This is why enterprise deployments remove the choice by configuring managed devices to trust only networks with a specific certificate.

In a lab you can reproduce the decision point. Show a test user two access points with the same name and ask them to connect. Observe that they choose by signal strength. Then configure the client to require a specific certificate and repeat; the client should refuse the wrong network regardless of what the user selects. This comparison demonstrates that a control which depends on user vigilance is weaker than one enforced by the device. Record the observation without inventing output, and keep every credential as a dummy value.

Education still matters for devices that cannot be managed. Users should be taught that network names are not identities, that unexpected login pages are suspicious, and that sensitive traffic should use application-layer encryption. These habits reduce risk but are not a substitute for cryptographic authentication. The identity controls belong in `03-Network-Security/Wireless-Security/` and in identity management material.

## 9. Evil twin in the WPA3 era

WPA3 changes the evil twin picture but does not remove it entirely. In WPA3-SAE, an attacker who does not know the password cannot complete the exchange with a client, so a fake network cannot attract a client that will then associate successfully, as described in [[SAE]]. In WPA3-Enterprise with certificate validation, a fake access point without the correct certificate is rejected by the client. These are meaningful improvements over WPA2-Personal.

However, transition mode weakens the guarantee. A network that supports both WPA2 and WPA3 may allow an attacker to advertise the WPA2 suite and steer a client toward the weaker exchange, as described in [[WPA3-Limitations]]. Legacy clients also remain a problem. The practical recommendation is to move to WPA3-only mode where client inventory permits and to require management frame protection. In an owned lab, verifying the advertised suites from the beacon confirms whether the stronger mode is actually active.

For an auditor, the finding is usually about configuration rather than the protocol. A network in transition mode, clients that do not validate certificates, or a shared password used across many people are all conditions that make an evil twin practical. Reporting these conditions with evidence from beacons and client configuration is more useful than stating that evil twins exist in theory. The remediation steps are collected in [[Wireless-Defense-Linux]].

## 10. Common mistakes

A common mistake is assuming encryption stops an evil twin. WPA2-Personal does not prove the network's identity, so it does not.

Another mistake is detecting by name alone. Names are copied, so BSSID, signal strength, and RSN element must be compared.

A third mistake is leaving client certificate validation optional. A single user override defeats the control, so managed devices should forbid the override rather than warn about it.

A fourth mistake is assuming the fake must use a different password. If the attacker knows the real shared key, the fake can match the security suite exactly, which makes detection rely entirely on BSSID, channel, and signal strength.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" and "IEEE 802.11" dissector references — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Security" — Wi-Fi Alliance, current. https://www.wi-fi.org/security. Accessed 2026-11-25.
- RFC 5216, "The EAP-TLS Authentication Protocol" — D. Simon et al., IETF, 2008. https://www.rfc-editor.org/rfc/rfc5216. Accessed 2026-11-25.
