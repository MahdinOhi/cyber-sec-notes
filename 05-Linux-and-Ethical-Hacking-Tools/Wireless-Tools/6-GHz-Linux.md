---
title: 6 GHz Band on Linux
aliases:
  - 6 GHz WiFi
  - WiFi 6E
  - 802.11 6 GHz
tags:
  - wireless
  - spectrum
  - 6ghz
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# 6 GHz Band on Linux

> [!info]+ Key idea
>
> The 6 GHz band gives WiFi a large, mostly clean range of spectrum with very wide channels and short range. It needs newer hardware and follows stricter power rules, and it is where several WPA3 features are commonly required.

## 1. Fundamentals: the 6 GHz band

The 6 GHz band covers frequencies roughly from 5925 to 7125 megahertz, although the portion allocated to WiFi differs by country. It was opened for WiFi use by regulators following demand for more spectrum, and the WiFi Alliance markets products that use it as WiFi 6E, where the E means extended. The underlying standard is IEEE 802.11ax, the same as WiFi 6, extended into a new band. The band comparison is in [[Frequency-Bands-Linux]].

The band has two main advantages. It is large, so many wide channels fit without overlapping, and it is relatively clean because fewer legacy devices operate there. It also has disadvantages. Higher frequencies give shorter range and poorer wall penetration than 2.4 GHz or 5 GHz, and regulators impose power limits that vary by access point class. Hardware must support the band; an adapter that works in 5 GHz does not necessarily work in 6 GHz.

Security is a practical reason to care about 6 GHz. WiFi Alliance certification for devices in this band requires WPA3 or equivalent security, which means SAE rather than a pre-shared key, and stronger management frame protection. A network in 6 GHz therefore tends to have a better baseline than an old 2.4 GHz network. This is a property of the certification and deployment, not of the frequency itself. The security protocols are described in [[WPA3-Linux]] and [[SAE]].

> [!warning]+ Authorized lab only
>
> Use only an owned access point and hardware that supports 6 GHz in your region. Obey the power rules, keep the lab signal local, and never analyse or interfere with third-party equipment.

## 2. History and terminology

Regulators in several regions made parts of the 6 GHz band available for unlicensed use around 2020, following years of discussion with incumbent users such as microwave links and television broadcasts. The WiFi Alliance introduced the WiFi 6E name to identify products that use 802.11ax in the new band. Later standards, including 802.11be marketed as WiFi 7, also use 6 GHz. Because terminology changed quickly, a product may be described by generation name, by amendment number, and by band, and these describe different things.

The distinction matters in security work. WiFi 6E is a marketing generation, not a security level. A device can support 6 GHz and still be misconfigured. The security comes from the RSN configuration, which should be WPA3 with SAE on a modern network. Always verify the security suite from beacons or from `iw dev wlan0 link` rather than inferring it from the product name. The protocol generations are covered in [[WPA2-Linux]] and [[WPA3-Linux]].

The rollout also introduced new access point categories. Standard-power access points use automatic frequency coordination with incumbent services in some regions, while low-power indoor access points have lower limits. These are regulatory classifications, not security classes. They affect which channels and power levels are available, which in turn affects lab planning. Consult the current rules for your region rather than relying on a fixed list, because allocations can change.

## 3. Technical internals: channels, width, and power

Channels in the 6 GHz band are numbered in a similar way to 5 GHz, with numbers such as 1, 5, 9, and so on mapping to centre frequencies in five megahertz steps. The large band allows channel widths up to one hundred and sixty megahertz, and newer standards support three hundred and twenty megahertz. Wider channels give higher throughput but fewer independent networks, exactly as in 5 GHz, only more so.

Power rules are the defining technical difference. Low-power indoor access points have a much lower limit than standard-power devices and are restricted to indoor use. Standard-power devices may use higher power but must coordinate with incumbent users in some regions. Linux enforces the applicable rules through the regulatory domain. The `iw reg get` command shows the per-band rules, and `iw list` shows which channels your hardware can actually use. Overriding these settings is not acceptable.

Because range is short, a 6 GHz lab works best in a single room with low power. This is convenient for security: the signal is naturally contained. It also means a capture must be close to the access point. A client at the edge of coverage may send frames at a low data rate, and a capture interface too far away will miss them. Keep the physical layout small and verify the signal strength with `iw dev wlan0 link`.

### 3.1 Channel reporting in frames

Beacons in 6 GHz still carry a DS Parameter Set element with the primary channel, and wide-channel information elements describe the rest. Radiotap headers in captures report the frequency and channel flags. Verifying both is good practice. If a tool does not display 6 GHz channels correctly, check the tool version and the radiotap support before suspecting the hardware. Some older capture software predates full 6 GHz decoding.

### 3.2 Security requirements in the band

Certification rules for 6 GHz require modern security, which in practice means WPA3 with SAE and protected management frames. This has a direct effect on the Aircrack-ng workflow. The offline wordlist attack against a WPA2 pre-shared key does not apply to a properly configured WPA3-SAE network, because SAE uses a different exchange that does not expose a hash for offline guessing in the same way. The limitation is discussed in [[WPA3-Limitations]] and [[Handshake-Concepts]]. This makes 6 GHz a good band for demonstrating what strong configuration prevents.

## 4. Practical: working in 6 GHz on Linux

The commands below check 6 GHz support and capture from a fixed channel. They assume an interface named wlan0 that supports the band and a lab access point on channel 37 or another channel permitted in your region.

```bash
# Find the 6 GHz band section in the capability report
iw list | grep -A 80 'Band 3'

# Display regulatory rules, including 6 GHz power limits
iw reg get

# Put the adapter into monitor mode and select a 6 GHz channel
sudo airmon-ng start wlan0
sudo iw dev wlan0mon set channel 37

# Confirm the tuned frequency and width
iw dev wlan0mon info
```

The exact band section number varies by device, so search the output of `iw list` for the frequencies around 6000 MHz rather than assuming a fixed index. If no 6 GHz channels are listed, the hardware or the regulatory domain does not permit them. Do not attempt to force them.

A short survey:

```bash
# Survey all supported channels briefly
sudo timeout 25 airodump-ng wlan0mon
```

Airodump-ng will list 6 GHz networks if the adapter and driver support them. Identify the lab access point by BSSID and channel, then lock the capture. Older versions of capture tools may not show 6 GHz correctly; verify the version and check the project documentation if results look wrong. The tool versions assumed in this series are listed in the style guide.

```bash
# Confirm the frequency of captured beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e radiotap.channel.freq | sort | uniq -c
```

Frequencies above 5900 MHz confirm 6 GHz capture. If the field is missing, the driver may not provide full radiotap metadata, which limits the analysis. See [[Packet-Capture-Wireless]] for capture quality factors.

> [!tip]+ Newer tools required
>
> 6 GHz support in capture tools is a moving target. Confirm the tool version and consult its official documentation before concluding that missing 6 GHz data is a hardware fault. Record the versions used in every lab note.

## 5. Security analysis: strong defaults and their limits

The strong security requirements in 6 GHz are a genuine improvement. WPA3 with SAE resists the offline dictionary attack that works against WPA2 pre-shared keys, and protected management frames are commonly required, which reduces deauthentication attacks. For a lab, this means the usual capture-and-wordlist demonstration will not succeed against a correctly configured 6 GHz network. That is a valuable result: it shows the value of modern configuration. See [[WPA3-Limitations]] for the accurate limits of what WPA3 does and does not solve.

It is important not to overstate this. WPA3 is not invulnerable, and misconfiguration is still possible. An access point that supports 6 GHz may also run a 2.4 GHz network with weaker settings, and a dual-band client can use the weaker one. Security must be consistent across all bands. A network is only as strong as its weakest accessible radio, which is a central point in [[Wireless-Defense-Linux]].

Detection in 6 GHz has a coverage problem. Many monitoring devices were built for 2.4 GHz and 5 GHz only, so a rogue access point in 6 GHz may go unseen. In an enterprise, sensors must cover every band in use. In a lab, state plainly which bands your adapter covers, and do not claim coverage you do not have. This honesty is part of the reporting discipline in [[Wireless-Monitoring]].

## 6. Advanced: wide channels and capture volume

A one hundred and sixty megahertz channel contains eight times the spectrum of a twenty megahertz channel. A capture on such a channel can be very large and can contain many frames, so filtering by BSSID is essential. If the capture adapter does not support the full width, frames on the uncovered portion are lost, which can produce a misleading picture of the network. Verify the width with `iw dev wlan0mon info` and compare it with the access point configuration.

For a lab that wants to explore wide channels, choose a clear channel and confirm that no neighbouring network overlaps it. Because the band is still relatively clean in many areas, this is often possible. Record the channel number and the width. Then take a short capture and compare its size with a twenty megahertz capture of the same duration. This gives a practical sense of how width affects data volume, which matters for disk planning in [[Capture-Quality]].

Automation for 6 GHz follows the same pattern as other bands. Parse `iw list` for supported frequencies, respect the regulatory domain, and tune one channel at a time. Do not hard-code a channel that may be illegal in your region. A simple script that reports supported 6 GHz channels and their power flags is a useful lab utility, provided its output is validated against `iw reg get`.

The short range of 6 GHz also changes how a site survey is done. More access points are needed, and each has a smaller cell. A survey must be performed at many points, and the results are more sensitive to doors and furniture. From a security standpoint this is helpful because the signal is naturally contained, but it means the baseline has more entries to maintain. See [[Access-Points-Linux]] for the site survey method.

## 7. Worked lab scenario

Confirm that your adapter supports 6 GHz using `iw list` and that the regulatory domain permits a channel in your region. Configure a lab access point with WPA3 and SAE on that channel at low power. Tune the capture interface to the channel and capture beacons, checking the frequency in radiotap and the RSN element in the beacon. Associate a client and confirm that the security suite shown by `iw dev wlan0 link` is WPA3. Attempt the usual handshake capture workflow and observe that a WPA3-SAE exchange does not yield the same offline test material as WPA2. Record every observation with the command used and the values reported. Keep all activity inside your own lab and never use real credentials.

## 8. Access point classes in practice

The regulatory classes for 6 GHz affect a lab more than the textbook description suggests. A low-power indoor access point has a modest transmit limit and is intended for a single building. It cannot legally be used outdoors in many regions. A standard-power access point can use higher power but has extra coordination duties in some countries. For a lab, the low-power indoor category is usually sufficient and keeps the signal naturally contained. Before deploying, check what class your equipment implements and what your regional rules allow.

This classification matters when interpreting a capture. A client at the edge of a low-power cell may use a low data rate and send frames that a distant capture interface misses. If a handshake appears incomplete, move the capture adapter closer before assuming a protocol problem. Similarly, a signal that seems surprisingly weak compared with a 5 GHz access point in the same room is normal for 6 GHz, because both the frequency and the power limit reduce range. Recording the power setting and the distance in the lab notes makes results reproducible.

Another practical detail is that some client devices will not scan 6 GHz until they see a suitable beacon or a hint from another band. This is a power-saving measure. In a lab with only a 6 GHz access point, an older client may not find it even though the hardware supports the band. If a client fails to associate, verify its 6 GHz support and try a dual-band configuration. This is an interoperability issue, not a security failure, and it is a good example of why band plans must consider client behaviour as well as radio theory.

## 9. Roaming and multi-band security

A 6 GHz access point is usually deployed alongside 2.4 GHz and 5 GHz radios in the same physical device. Each radio has its own BSSID and its own beacon stream. Clients roam between bands based on signal quality and on steering settings. From a security standpoint, the key requirement is that all bands offer the same level of protection. If the 6 GHz radio uses WPA3-SAE while the 2.4 GHz radio uses WPA2 with a weak key, a client that roams downward loses the benefit of the stronger configuration.

This is a common real-world weakness. An organisation may enable modern security on its newest radios while leaving older radios in legacy mode for compatibility. An attacker who can influence band selection, or who simply waits for a client to roam, can target the weaker radio. The defense is to inventory clients, remove those that require obsolete security, and configure a consistent suite everywhere. This principle is explained in [[Wireless-Defense-Linux]] and is more important than any single band feature.

For the lab, configure all radios with the same security settings whenever the hardware allows it, and verify each radio independently by reading its beacons and its RSN element. Do not assume that setting security on one band applies to the others. A short capture on each BSSID confirms the configuration. This habit of verifying each radio separately is part of the client and access point analysis in [[BSSID-and-Client-Analysis]].

## 10. Common mistakes

A common mistake is assuming 5 GHz support implies 6 GHz support. Check `iw list` explicitly.

Another mistake is treating WiFi 6E as a security level. Security comes from the RSN configuration, not the generation name.

A third mistake is overriding the regulatory domain to gain channels. The rules protect other services and must be followed.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED 6E" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-6. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
