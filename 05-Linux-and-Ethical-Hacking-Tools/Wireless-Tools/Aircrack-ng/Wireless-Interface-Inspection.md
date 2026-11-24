---
title: Wireless Interface Inspection
aliases:
  - Inspect Wireless Interfaces
  - Wireless Interface Discovery
tags:
  - wireless
  - aircrack-ng
  - linux
  - tool
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Interface Inspection

> [!info]+ Key idea
>
> Before any capture, inspect the adapter with `iw dev` and `iw list`. These commands tell you the interface name, current mode, driver capabilities, supported bands, and regulatory limits.

## 1. Fundamentals: why inspect first

Wireless tools depend on hardware and driver capabilities more than most software. An adapter may support monitor mode but not injection, capture on 2.4 GHz but not 6 GHz, or have a mode that changes names when airmon-ng runs. Guessing these details wastes time and leads to false conclusions, especially when a failure is blamed on a tool rather than on a missing hardware capability. Inspection commands report what the system actually supports, which is the only reliable basis for planning a lab, because documentation for a device family often does not match the specific chipset and driver in front of you. This note explains the commands; the hardware limits behind them are covered in [[Driver-Compatibility]].

Inspection is also a safety habit. Confirming the regulatory domain and the channels available prevents accidental operation on a channel that is not permitted where you are, and a wrong domain can silently disable channels or reduce transmit power in ways that look like hardware failures. It also confirms which adapter you are about to use, which matters when several are present. In an isolated lab you still need to know which device is the lab adapter and which is your normal connection, because changing the wrong one can disconnect the machine and interrupt the exercise.

The main commands are `iw dev`, `iw list`, `iw reg get`, and `ip link show`, supplemented by driver identification tools when a capability needs explaining. Older documentation uses `iwconfig` and `iwlist`, which are deprecated and lack support for newer bands. Use `iw` on current systems and note the version assumed, which is the version in Ubuntu 24.04 and Kali 2025.x, before relying on any specific output format.

> [!warning]+ Authorized lab only
>
> Inspect only systems you own or are authorized to assess. Inspection itself is passive, but it is the first step toward actions that must stay inside an owned lab, so the authorization boundary applies to the whole workflow from this point onward.

## 2. The `iw dev` command

`iw dev` lists wireless interfaces with their current mode and configuration.

```bash
# List all wireless interfaces
iw dev

# Show details of one interface
iw dev wlan0 info

# Show link state for an associated interface
iw dev wlan0 link
```

The first command produces a list of interface names, each followed by details such as the interface index, MAC address, mode, and channel. The second command focuses on one interface. The third reports the current association, including the BSSID, signal strength, and security suite, as described in [[BSSID-and-Client-Analysis]].

The important fields in the output are the interface name, the type, and the channel, and each should be copied into the lab record before any changes are made. The type should be `managed` for a normal client or `monitor` after preparation, as described in [[Managed-Mode]] and [[Monitor-Mode]]. The channel and frequency tell you where the interface is tuned. Record these values before starting a lab so that restoration is straightforward.

Expected output varies by hardware and is not reproduced here. A learner should run the command and describe the actual output in their notes, because the exercise of interpreting real output is where the knowledge becomes durable. This is the practice required by the style guide: record what was observed and label anything illustrative.

### 2.1 Interface names

Names such as wlan0 are assigned by the kernel and may change after a mode change, especially when airmon-ng creates a new interface such as wlan0mon, as described in [[Airmon-ng]]. Never assume a name; confirm with `iw dev` before each command. A wrong interface name is one of the most common causes of confusing errors in a lab, because the command may fail with a message that does not mention the name at all.

## 3. The `iw list` command

`iw list` reports the radio capabilities of a device: supported bands, frequencies, channel widths, and interface modes.

```bash
# Show all radio capabilities
iw list

# Show only the supported interface modes
iw list | grep -A 12 'Supported interface modes'

# Show band sections for frequency planning
iw list | grep -n -E 'Band|Frequencies'
```

Look for a section titled Supported interface modes, which lists every mode the driver advertises for that radio. If `monitor` is present, the driver can create a monitor-mode interface. If `AP` is present, the device can act as an access point, which is useful for building an owned lab, as described in [[Access-Points-Linux]]. These are separate capabilities, and a device may have one without the other.

The band sections list frequencies and channels, including any restrictions such as radar detection or disabled channels, which vary by region and by hardware. This is where you confirm support for 2.4 GHz, 5 GHz, or 6 GHz, as described in [[Frequency-Bands-Linux]]. If a band is absent, the hardware does not support it, and no software setting will add it.

```bash
# List the device's driver and bus information
ethtool -i wlan0
lspci -nnk | grep -A 3 -i network
lsusb | grep -i wireless
```

These commands identify the driver and hardware, which is useful when consulting compatibility information, as described in [[Driver-Compatibility]]. The exact output depends on the machine, so record it rather than copying an example from a tutorial or from another lab.

### 3.1 Regulatory domain

```bash
# Show the current regulatory domain and per-band rules
iw reg get
```

The regulatory domain determines which channels and power levels are legal. A channel that appears in `iw list` may still be disabled by the domain, or limited to low power. Setting a permissive domain to gain channels is irresponsible and may be illegal, as discussed in [[Channels-Linux]]. If the domain is wrong for your location, correct it according to the documented method for your distribution rather than forcing hardware overrides.

## 4. The `ip` command and interface state

`ip link show` reports the administrative state of an interface, which matters because most drivers refuse a mode change while the interface is up.

```bash
# Show the state of all interfaces
ip link show

# Bring an interface down and up
sudo ip link set wlan0 down
sudo ip link set wlan0 up

# Show addresses assigned to interfaces
ip addr show
```

An interface marked UP is active and can be used, while one marked DOWN is administratively disabled and must be brought up before capture. The `ip link set ... down` step is part of the mode change sequence, as described in [[Monitor-Mode]]. The `ip addr show` command displays IP addresses, which are absent on a monitor-mode interface because it does not associate, as described in [[Monitor-Mode]].

### 4.1 Detecting conflicts

```bash
# Show processes that may use wireless interfaces
sudo airmon-ng check
```

Airmon-ng can list processes such as network managers and DHCP clients that may interfere with mode changes or capture. This is a passive check that reports process names and PIDs, as described in [[Airmon-ng]]. Stopping them is optional and belongs in a lab, as described in [[Monitor-Mode-Problems]], because it can disrupt normal networking on the machine.

## 5. Practical: a complete pre-lab inspection

A good pre-lab record contains the interface name, current mode, driver, supported modes, supported bands, regulatory domain, and the BSSID of the lab access point. The following sequence collects these values.

```bash
iw dev
iw dev wlan0 info
iw list
iw reg get
ethtool -i wlan0
sudo airmon-ng check
```

Record each result in the lab notes, including the exact command used, so that the inspection can be repeated and compared later. Then verify the lab access point by scanning from a managed interface:

```bash
sudo iw dev wlan0 scan | grep -E 'BSS |SSID|signal|freq'
```

Identify your access point by both name and BSSID, as described in [[SSID]] and [[BSSID]]. If several networks appear, reduce transmit power on your own access point or improve physical isolation before continuing, because neighbouring traffic will otherwise pollute every later capture. The inspection is complete when you can state, from evidence, which adapter you will use, what it supports, and which network is yours.

> [!tip+] One table, many uses
>
> A small table of adapter name, driver, modes, bands, domain, target BSSID, and channel saves time in every later stage and makes the lab report reproducible.

## 6. Security analysis of inspection data

Inspection data is sensitive in a subtle way. The scan reveals nearby network names and BSSIDs, and the interface details reveal hardware addresses. In a lab these are your own values, but a capture made during inspection may include neighbouring networks. Handle the data with restricted permissions and filter captures to your BSSID, as described in [[BSSID-and-Client-Analysis]]. In an enterprise, such information can be used for reconnaissance, so it should not be shared carelessly.

Inspection also reveals regulatory settings. A misconfigured domain can indicate that a device was imported from another region, which may affect legality and performance. Correct it according to local rules; do not exploit it to gain channels. This is part of responsible operation and is described in [[Channels-Linux]].

For an auditor, inspection is evidence. The report should state the adapter, driver, and capabilities used, because results cannot be interpreted without them. A handshake capture that fails on one adapter may succeed on another with better driver support, and knowing which was used explains the outcome. See [[Capture-Quality]].

## 7. Advanced: scripting inspection

A script can gather inspection data into a single report. Use `iw dev` for interface names, `iw list` for capabilities, and `iw reg get` for the domain. Parse the output carefully because formatting varies between iw versions, and validate each value before using it. Keep values in the form the commands provide rather than converting them, and exit with a clear error if an expected field is missing.

Such a script is useful as a pre-flight check before a lab sequence. It can confirm that the chosen adapter supports monitor mode and the required band before any mode change is attempted. This prevents the common mistake of discovering a hardware limitation after starting a capture. Label any such script as educational if it is written for learning, and keep it inside the lab.

Inspection data can also feed a monitoring baseline, as described in [[Wireless-Monitoring]], because the expected adapter, BSSID, and channel are precisely the values a detector compares against. The expected BSSID and channel of your access point are part of that baseline, and the adapter used to observe them should be recorded. This turns a one-time check into a repeatable comparison.

## 8. A worked inspection session

Consider a lab machine with two wireless adapters: one built-in device used for normal connectivity and one USB adapter dedicated to capture. The first command, `iw dev`, lists both, and the learner should record which is which by their MAC addresses and driver names. This matters because switching the wrong adapter to monitor mode would disconnect the machine from its normal network. A physical label on the USB adapter makes the mapping unambiguous.

Next, `iw list` is run for the USB adapter alone. The learner records the supported interface modes, looking for monitor and injection-related capabilities, and the band sections, looking for 2.4 GHz and 5 GHz support. If the adapter lacks 6 GHz, the lab will focus on the lower bands, and that limitation is stated in the notes. The regulatory domain from `iw reg get` is recorded next, confirming which channels are available. These four pieces of information determine what the rest of the lab can do.

The learner then scans with the built-in adapter in managed mode to identify the lab access point by name and BSSID. The record now contains the capture adapter, its capabilities, the domain, the target BSSID, and the channel. Only then is the capture adapter switched to monitor mode. This order matters: inspection before action prevents mode changes on the wrong device and confirms that the planned capture is possible. It is the professional habit of measuring before changing.

At the end of the lab, the same commands are run again to confirm restoration. The capture adapter should be back in managed mode, the built-in adapter unchanged, and the regulatory domain as it was. Recording the before and after states makes cleanup verifiable rather than assumed.

## 9. Reading capability output carefully

Capability output is easy to misread. A listed mode means the driver advertises support, but it does not guarantee that every operation works. Injection, in particular, may fail even when monitor mode is present, because firmware may not expose raw transmission. The only reliable check is a controlled test on your own equipment, as described in [[Aireplay-ng]] and [[Driver-Compatibility]].

Similarly, a channel listed in `iw list` may be restricted by the regulatory domain. A channel marked as disabled or limited to low power should not be used at higher power. The regulatory settings exist to protect other services, and overriding them is not acceptable. If a needed channel is unavailable, choose another for the lab.

Band sections can be long, and a beginner may mistake a frequency for a channel number. A channel is a numbered slice, and a frequency is its centre in megahertz, as described in [[Channels-Linux]]. Reading both together builds the correct mental model. For example, a 2.4 GHz network on channel 6 has a centre frequency near 2437 MHz, which `iw dev` should report as the tuned frequency.

## 10. Common mistakes

A common mistake is assuming the interface name remains stable after using airmon-ng. Confirm with `iw dev` every time.

Another mistake is reading `iw list` without checking the regulatory domain. A supported channel may still be unavailable where you are.

A third mistake is using deprecated `iwconfig` on a modern system. Use `iw`, which supports current bands and modes and is the tool whose output this note describes.

A fourth mistake is confusing the interface mode with the driver capability. A device can advertise monitor mode in `iw list` while currently being in managed mode, as shown by `iw dev`. Both pieces of information are needed.

## References

- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `ip(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ip.8.html. Accessed 2026-11-25.
- `ethtool(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ethtool.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Supported cards" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=compatibility_drivers. Accessed 2026-11-25.
