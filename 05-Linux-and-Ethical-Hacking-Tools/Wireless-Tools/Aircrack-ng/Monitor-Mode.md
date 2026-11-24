---
title: Monitor Mode
aliases:
  - WiFi Monitor Mode
  - RFMON
tags:
  - wireless
  - aircrack-ng
  - interface-mode
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Monitor Mode

> [!info]+ Key idea
>
> Monitor mode is a wireless interface mode that delivers every received frame to userspace without associating with an access point. It is the foundation of passive capture and the mode Aircrack-ng needs.

## 1. Fundamentals: what monitor mode is

Monitor mode, sometimes called RFMON, is a mode of a wireless network interface in which the adapter receives all frames on the tuned channel rather than only frames addressed to it. A normal interface in managed mode associates with an access point and filters traffic, discarding management frames and frames for other devices, so an ordinary application sees only traffic intended for that machine. A monitor-mode interface passes those frames to userspace, which is what allows a tool to see beacons, probe requests, and handshakes. This is described in [[Wireless-Frames]] and [[Managed-Mode]].

Monitor mode does not associate with a network. There is no BSSID, no authentication, and no data connection, so the interface cannot be used for ordinary network access while it is in this mode. The interface is a passive listener, which is why capture is difficult to detect. It may also be used for injection if the driver supports it, but capture and injection are separate capabilities, as described in [[Driver-Compatibility]].

The mode is a property of the interface and the driver. Not every adapter supports it, and support depends more on the chipset and Linux driver than on the device brand. Check with `iw list`, as described in [[Wireless-Interface-Inspection]]. Monitor mode is the prerequisite for airodump-ng, described in [[Airodump-ng]], and for the capture workflow in [[Packet-Capture-Wireless]], which is why enabling it is almost always the first practical step in a lab.

> [!warning]+ Authorized lab only
>
> Use monitor mode only to observe networks you own or are authorized to assess. Passive capture of third-party networks is illegal in many places and is outside the scope of this series.

## 2. History and purpose

Monitor mode was designed for network analysis and debugging, where engineers needed visibility into the radio link to diagnose problems that were invisible from the normal network stack. That origin explains why the mode exposes raw frames rather than a cleaned-up view. Engineers needed a way to see raw 802.11 frames to diagnose problems, so drivers exposed a mode that bypassed normal filtering. Security tools later adopted it because it gives visibility into management frames that a normal interface never shows. The mode itself is neutral; its use depends on authorization, and the same ability to see every frame that helps an engineer fix a network also lets an observer record traffic from devices nearby.

The distinction between monitor and managed modes is worth understanding early, because most confusing failures come from using the wrong mode for the task. A managed interface is the right tool for connecting to a network, and a monitor interface is the right tool for observing one. Managed mode is the normal operating mode for a client, where the interface connects to an access point and sends user traffic. Monitor mode is for observation and, on supported hardware, injection. A single physical adapter generally operates in one mode at a time, though some drivers can create a second virtual interface. Airmon-ng manages this, as described in [[Airmon-ng]].

## 3. Technical internals: how frames reach userspace

In managed mode, the driver and mac80211 process frames and pass only relevant data to the network stack, as described in [[IEEE-802.11-Linux]]. Management and control frames are handled internally and are not delivered to ordinary applications. In monitor mode, the driver delivers frames with radiotap headers before that filtering. Radiotap metadata includes the channel, signal strength, and data rate, described in [[Packet-Capture-Wireless]].

```mermaid
flowchart TD
    HW["Adapter receives frame"] --> DRV["Driver adds radiotap metadata"]
    DRV --> MODE{"Interface mode"}
    MODE -->|Managed| STACK["Normal network stack"]
    MODE -->|Monitor| USER["Userspace capture tool"]
    USER --> FILE["Capture file"]
```

The diagram shows the fork. In managed mode the frame goes to the network stack; in monitor mode it goes to a userspace tool. This is why a monitor-mode interface cannot be used for ordinary browsing at the same time, and why a separate adapter is often convenient.

Channel tuning is part of monitor mode and applies whether the interface is used for a brief survey or a long capture. Only one channel at a time is heard unless a tool actively hops the interface, which has the timing consequences described below. A monitor interface receives on one channel at a time, and tools may hop channels on a timer, as described in [[Wireless-Channel-Selection]]. To capture a complete handshake, lock to the access point's channel because the exchange is short, as described in [[Handshake-Concepts]].

### 3.1 Radiotap headers

Radiotap is a flexible metadata format added by the driver. It carries fields such as the frequency, channel flags, signal strength, noise, and data rate. These fields are not part of the 802.11 frame but are essential for analysis. A capture without radiotap is much less useful, which is one aspect of [[Capture-Quality]]. Wireshark exposes them as the radiotap protocol, described in [[Capture-Analysis]].

### 3.2 Injection support

Some drivers allow a monitor-mode interface to transmit raw frames. This is injection, used by aireplay-ng, described in [[Aireplay-ng]]. Injection is a separate capability from capture and must be checked independently. A driver may deliver frames in monitor mode but reject raw transmission. The compatibility list maintained by the project and the local `iw list` output are the sources of truth, as described in [[Driver-Compatibility]].

## 4. Practical: enabling and verifying monitor mode

The following commands use `iw`, the modern Linux wireless configuration tool. They assume an interface named wlan0 and root privileges.

```bash
# Show current mode and interface details
iw dev wlan0 info

# Confirm the driver supports monitor mode
iw list | grep -i -A 5 'Supported interface modes'

# Bring the interface down before changing mode
sudo ip link set wlan0 down

# Set the interface to monitor mode
sudo iw dev wlan0 set type monitor

# Bring it back up and verify
sudo ip link set wlan0 up
iw dev wlan0 info
```

The expected result is that `iw dev wlan0 info` reports `type monitor`. If it reports an error, the driver may not support the mode or a conflicting process may control the interface. The `ip link set ... down` step is required because most drivers refuse a mode change while the interface is up. See [[Monitor-Mode-Problems]] for common failures.

Airmon-ng automates these steps and also tries to stop conflicting processes:

```bash
# Use airmon-ng to create a monitor-mode interface
sudo airmon-ng check kill
sudo airmon-ng start wlan0

# Confirm the new interface
iw dev
```

The `check kill` option stops processes such as network managers that may interfere. This disrupts normal networking on the adapter, so it belongs in a lab, as described in [[Airmon-ng]]. Record the name of the monitor interface, often wlan0mon, because later commands use it explicitly.

```bash
# Verify frames are arriving
sudo timeout 10 airodump-ng wlan0mon -c 6
```

If networks appear, monitor mode is working on that channel and frames are reaching userspace as expected. If nothing appears, check the channel, the driver, and whether a neighbouring network exists. See [[Wireless-Channel-Selection]] and [[Troubleshooting-Aircrack]].

> [!tip]+ A mode change is not a capture
>
> Seeing `type monitor` confirms configuration, not reception. Always verify that frames actually arrive before starting a long capture.

## 5. Security analysis: risks of monitor mode

Monitor mode itself is passive when used for capture, but the same interface may support injection. An operator who runs an injection command can affect real networks, so monitor mode should be treated as a capability with legal and ethical boundaries. Use a dedicated lab adapter, keep transmit power low, and stop monitor mode when finished. These habits prevent accidental interference.

Because monitor mode bypasses normal filtering, it also exposes frames from neighbouring networks. A capture file may contain addresses and names from devices you do not intend to study. Handle captures as sensitive data, restrict permissions, and filter by BSSID where possible, as described in [[BSSID-and-Client-Analysis]]. In a lab, reduce transmit power so fewer neighbouring signals are present.

Detection of a monitor-mode listener is essentially impossible when the device only receives, because it transmits nothing and leaves no trace in the network being observed. An injector can sometimes be located by signal strength, but a passive listener cannot. An active injector can sometimes be located using signal strength, as described in [[Wireless-Monitoring]]. The ethical conclusion is that authorization, not detectability, governs use.

## 6. Advanced: virtual interfaces and limitations

Some drivers allow multiple virtual interfaces on one radio, which is useful when you want to keep a normal connection while capturing on the same hardware. A common pattern is one managed interface for ordinary connectivity and one monitor interface for capture. This depends on the driver and is reported by `iw list` and `iw dev` after creation. If the driver does not support it, a second physical adapter is needed. A lab with two adapters is convenient because one can stay associated while the other captures.

Channel time is shared among virtual interfaces. A monitor interface and a managed interface on the same radio must use the same channel unless the hardware supports multiple channels, which most consumer devices do not. If the managed client roams to another channel, the monitor interface follows, which can disrupt a capture. Keeping the capture on a dedicated adapter avoids this problem, as described in [[Capture-Quality]].

Monitor mode also loses some frames on busy channels. The driver and hardware determine how many frames per second can be delivered to userspace. A capture may therefore be incomplete even when the mode is correct, and a missing frame in the wrong place can look like an attack when it is simply a dropped frame. Filtering by BSSID reduces load and improves completeness, as described in [[Wireless-Channel-Selection]]. For precise analysis, a higher-quality adapter is worth more than software tuning.

For automation, a script can check `iw dev` for the expected mode and the expected frequency before running a capture, exiting with a clear message if either is wrong. Validate the interface name and the reported mode, and exit with a clear error if they differ. Such a guard is a small but useful part of an audited workflow, preventing a capture from starting with the wrong configuration.

## 7. Verifying a monitor-mode capture end to end

Enabling the mode is only the first check. A complete verification follows the path a frame takes. Confirm the interface type with `iw dev wlan0mon info`. Confirm the tuned frequency with the same command, because a wrong channel is the most common silent failure. Run a short airodump-ng survey and check that beacons from your own access point appear. Then save a short capture and use tshark to list the SSIDs and BSSIDs present. If any of these stages fails, stop and fix that stage before proceeding.

```bash
# Confirm mode and frequency
iw dev wlan0mon info

# Capture a short sample on the target channel
sudo timeout 15 airodump-ng wlan0mon -c 6 -w verify

# List beacons and their SSIDs from the sample
tshark -r verify-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ssid -e radiotap.channel.freq | sort -u
```

The final command should show your lab network's BSSID, name, and the expected frequency. If it shows nothing, the interface is not receiving frames despite being in monitor mode. Common causes are a wrong channel, a driver that reports monitor mode but does not deliver frames, or a regulatory domain that blocks the channel. Work through the troubleshooting notes in [[Monitor-Mode-Problems]] and [[Troubleshooting-Aircrack]] rather than repeating the same command.

Once beacons are confirmed, associate a client and check that data frames and EAPOL frames appear. A capture that contains beacons but no EAPOL frames is normal if no client connected during the sample, which is why a controlled reconnect is part of the workflow described in [[Deauthentication-Linux]]. Verification at each stage turns a mysterious failure into a specific, fixable problem.

## 8. Monitor mode for different tasks

Monitor mode serves several tasks, and each has different settings. For a survey, channel hopping is useful because it finds networks across the band, as described in [[Airodump-ng]]. For a handshake capture, a locked channel and BSSID filter are essential because the exchange is short, as described in [[Wireless-Channel-Selection]]. For traffic analysis, a long capture on one channel with radiotap metadata is important, as described in [[Capture-Analysis]]. Using one setting for all tasks causes problems: hopping during a handshake capture misses frames, and a narrow filter during a survey hides other networks.

Injection tasks add another requirement. The interface must support raw transmission in monitor mode, which is separate from reception, as described in [[Aireplay-ng]]. A driver may work perfectly for airodump-ng and fail for aireplay-ng. Confirm injection capability before planning a lab that needs a forced reconnect. The compatibility documentation and `iw list` are the starting points, described in [[Driver-Compatibility]].

Cleanup is part of using monitor mode responsibly and is required by the lab discipline of this vault, which expects every change to be undone and verified. After the lab, stop the monitor interface and restore managed mode, as described in [[Airmon-ng]]. Verify with `iw dev` that the interface is back in its original state. An adapter left in monitor mode may fail to connect to a normal network later, which is a nuisance and a sign of an unfinished task. Recording the original interface name and mode before starting makes restoration reliable.

## 9. Common mistakes

A common mistake is assuming the interface name after using airmon-ng. It may become wlan0mon rather than wlan0, so always confirm with `iw dev`.

Another mistake is trying to change mode while the interface is up. Bring it down first with `ip link set ... down`.

A third mistake is confusing monitor mode with injection support. Verify each capability separately before planning a workflow, because a tool that captures perfectly may still fail to transmit.

A fourth mistake is leaving channel hopping enabled during a handshake capture. The exchange lasts a fraction of a second, so the interface must stay on the access point's channel.

## References

- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `ip(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ip.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Supported cards" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=compatibility_drivers. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
