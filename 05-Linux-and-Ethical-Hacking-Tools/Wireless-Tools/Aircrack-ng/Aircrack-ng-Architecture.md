---
title: Aircrack-ng Architecture
aliases:
  - Aircrack-ng Suite Architecture
  - Aircrack-ng Internals
tags:
  - wireless
  - aircrack-ng
  - architecture
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Aircrack-ng Architecture

> [!info]+ Key idea
>
> Aircrack-ng is a set of cooperating tools around a capture file. Understanding which tool touches the interface, which reads the file, and which works offline explains both the workflow and its limitations.

## 1. Fundamentals: a suite, not a program

Aircrack-ng is a collection of separate programs that share a simple data format. Each program has one job: prepare an interface, capture frames, inject frames, or analyse a capture offline. They communicate through files rather than through a shared running process. This design makes the suite flexible, because any tool can be replaced or run on a different machine, but it also means the user must understand the sequence and verify each stage. The overview in [[Aircrack-ng-Overview]] introduces the tools; this note explains how they fit together internally.

The central artefact is a capture file in pcap format. Airodump-ng writes it, Wireshark and tshark can read it, and aircrack-ng consumes it. Because the file is the interface between tools, a good capture is more valuable than any particular command. The capture process is described in [[Packet-Capture-Wireless]] and the verification of its contents in [[Capture-Analysis]].

The suite sits on top of the Linux wireless stack. It does not implement its own 802.11 MAC; it relies on the kernel and driver for frame delivery and transmission. This is why driver support determines what works, as described in [[Driver-Compatibility]] and [[IEEE-802.11-Linux]].

> [!warning]+ Authorized lab only
>
> All examples assume an access point you own in an isolated lab with dummy credentials. Never use the suite against third-party networks.

## 2. History of the design

The original Aircrack tool recovered WEP keys from captured frames. As the project expanded, separate tools were added for interface management, capture, injection, and analysis. This growth produced the modular suite rather than a single monolithic program. The design reflects the Unix tradition of small tools that do one thing and exchange data through files. It also reflects the reality of wireless work, where capture and injection require an adapter but analysis does not.

The shift from WEP to WPA changed the role of the offline tool. WEP recovery worked on large collections of data frames, while WPA and WPA2 recovery works on a captured four-way handshake, as described in [[Handshake-Concepts]]. The tool architecture did not change, but the type of capture needed did. WPA3 further changed the workflow because the offline test does not apply, as described in [[WPA3-Limitations]]. The architecture survived these changes because the capture file is a general-purpose container.

## 3. The Linux wireless stack beneath the suite

The kernel provides the foundation. A wireless adapter and its driver connect to the mac80211 subsystem, which handles the MAC layer, and cfg80211, which handles configuration and regulatory rules. Userspace tools reach these layers through Netlink. In monitor mode, frames are delivered to userspace before normal processing, which is what allows airodump-ng to see management and control frames. Injection works by writing a frame to the interface, which the driver transmits if it supports it.

```mermaid
flowchart TD
    HW["Adapter and firmware"] --> DRV["Device driver"]
    DRV --> MAC["mac80211"]
    MAC --> CFG["cfg80211"]
    CFG --> NL["Netlink"]
    NL --> TOOLS["Aircrack-ng tools"]
    NL --> STACK["Normal network stack"]
```

The diagram shows the layers. Aircrack-ng never bypasses the driver; it uses the capabilities the driver exposes. This is why a tool can capture but not inject on some hardware. The distinction is described in [[Monitor-Mode]] and [[Aireplay-ng]].

Radiotap headers are added by the capture driver and carry metadata such as signal strength and channel, as described in [[Packet-Capture-Wireless]]. They are not part of the 802.11 frame but are essential for analysis. A capture without radiotap loses much of its value, which is a capture quality issue discussed in [[Capture-Quality]].

### 3.1 Modes and interfaces

A wireless interface has a mode, such as managed, monitor, or access point, as described in [[Managed-Mode]] and [[Monitor-Mode]]. Aircrack-ng needs monitor mode for passive capture and usually for injection. Airmon-ng creates a separate monitor-mode interface or changes the existing one, as described in [[Airmon-ng]]. The interface name matters because every later command names it explicitly.

### 3.2 Process conflicts

A network manager or a DHCP client may control an interface and interfere with mode changes or capture. Airmon-ng can identify and stop conflicting processes, as described in [[Monitor-Mode-Problems]]. Conflicts are a common source of confusing behaviour, such as an interface that appears in monitor mode but receives no frames. Checking the process list is part of systematic troubleshooting, covered in [[Troubleshooting-Aircrack]].

## 4. Data flow through the tools

The practical workflow has a clear data flow. First, airodump-ng surveys channels and lists access points and clients. Second, it captures frames on a chosen channel, filtered to a BSSID, and writes a pcap file. Third, aireplay-ng may inject frames to cause a reconnect, which produces a fresh handshake in the capture. Fourth, aircrack-ng reads the saved file and tests candidate passwords. Optional tools decrypt traffic when a key is known or produce graphs from the metadata.

```mermaid
flowchart TD
    SURVEY["Airodump-ng survey"] --> TARGET["Choose BSSID and channel"]
    TARGET --> CAPTURE["Airodump-ng capture to pcap"]
    INJECT["Aireplay-ng injection"] --> CAPTURE
    CAPTURE --> VERIFY["Tshark verifies EAPOL frames"]
    VERIFY --> TEST["Aircrack-ng offline test"]
    TEST --> REPORT["Report result"]
```

The diagram shows why verification sits between capture and test. A capture that lacks the required EAPOL frames cannot be tested, and discovering this after running the offline tool wastes time. The verification step is described in [[Handshake-Concepts]].

Each tool reads its input and writes output without modifying the others. This means a capture can be revisited later with a different analysis, which is valuable for learning. It also means the analyst must manage files carefully: name them with the network, channel, and date, and keep them in a dedicated folder. See [[Capture-Analysis]] for the analysis workflow.

## 5. Internal working of each component

Airmon-ng is a shell script that inspects interfaces, stops conflicting processes, and uses `iw` or older `iwconfig` commands to set monitor mode. It does not capture frames itself. Its output is an interface ready for use, described in [[Airmon-ng]].

Airodump-ng uses the monitor-mode interface to receive frames and builds a display of access points and clients. It also writes raw frames to a capture file. Its channel hopping is implemented by retuning the interface on a timer, which is why a locked channel is needed for a complete handshake, as described in [[Wireless-Channel-Selection]] and [[Airodump-ng]].

Aireplay-ng constructs 802.11 frames and writes them to the interface for transmission. It supports several frame types and attack patterns, but in this series it is used mainly for controlled deauthentication on an owned network, as described in [[Aireplay-ng]] and [[Deauthentication-Linux]]. Injection fails on drivers that do not support it, which is described in [[Driver-Compatibility]].

Aircrack-ng reads a capture file, identifies handshake frames, and performs the offline password test. It does not need a wireless adapter and can run on a different machine. Its result depends on password quality and wordlist coverage, as described in [[Aircrack-ng-Tool]] and [[Wordlist-Based-Auditing]].

Airdecap-ng decrypts captured traffic when the key is known, which is useful for analysing traffic after an authorized recovery. Airbase-ng creates a software access point for lab experiments, and airgraph-ng produces graphs from capture metadata. These tools are optional for the core workflow but demonstrate the suite's breadth.

### 5.1 What the offline tool actually checks

For a WPA2-Personal capture, aircrack-ng derives a candidate PMK from a guessed password and the SSID, derives the PTK from the captured nonces and addresses, and checks the message integrity check from the handshake. A match indicates a correct guess. It never sends frames and never contacts the access point. This is why the workflow is passive with respect to the network even though it can be computationally heavy. See [[PMK]], [[PTK]], and [[Handshake-Concepts]].

## 6. Practical: inspecting the architecture on Linux

The following commands reveal the layers the suite relies on. They are safe on your own hardware and are useful before a lab exercise.

```bash
# List wireless interfaces and their modes
iw dev

# List supported modes, bands, and channels
iw list

# Show monitor-mode details after preparation
sudo airmon-ng start wlan0
iw dev wlan0mon info

# Confirm the tools are installed and their versions
aircrack-ng --help | head -n 5
```

The `iw dev` command shows interface names and modes. The `iw list` output shows whether monitor and injection-related capabilities exist. The `iw dev wlan0mon info` command confirms the monitor interface was created. The help output gives the installed version, which should be recorded in lab notes. Illustrative output is not reproduced here; record what your hardware reports.

```bash
# Show the modules associated with the wireless driver
lsmod | grep -E 'cfg80211|mac80211|iwlwifi|ath|ath10k|rtl'
```

The module list confirms which driver is loaded. This is useful when a capability is missing, because the driver name determines which documentation and compatibility information apply. See [[Driver-Compatibility]] for what to do when a driver lacks a required feature.

> [!tip]+ Trace the layers when debugging
>
> When a workflow fails, check each layer in order: interface mode, driver capability, channel tuning, beacon reception, and EAPOL presence. This mirrors the architecture and avoids random trial and error.

## 7. Security analysis of the architecture

The architecture has a security implication: the suite trusts the driver and the capture file. A driver that misreports frames or a corrupted capture can lead to wrong conclusions. Verification with an independent tool such as tshark is therefore part of sound practice, as described in [[Capture-Analysis]]. A report should be based on evidence that has been cross-checked, not on one tool's status message.

The offline nature of the password test means it can be moved to a separate, isolated machine. This is useful for handling sensitive captures, because the analysis machine does not need network access. In a lab, analysing a capture offline also reduces the chance of accidentally interacting with a live network. Keep captures on storage with restricted permissions.

Because injection uses the same interface as capture, a compromised or misconfigured system could transmit frames unintentionally. This is a reason to use a dedicated lab adapter and to stop monitor mode when finished. Cleanup is part of every lab in this vault. See [[Aircrack-ng-Overview]] for the full lab sequence and cleanup expectations.

## 8. Advanced: limits imposed by hardware and standards

Not all adapters support the same modes. A chipset may support monitor mode but not injection, or capture on 2.4 GHz but not 6 GHz, as described in [[Frequency-Bands-Linux]] and [[Driver-Compatibility]]. These limits are properties of the hardware and driver, not of the suite. An auditor must document the adapter and driver used, because results cannot be reproduced without that information.

Standards also impose limits. WPA3-SAE does not provide an offline verifier, so the offline tool cannot recover a password from an SAE handshake, as described in [[WPA3-Limitations]]. Enterprise authentication has no shared key to test, as described in [[802.1X-Linux]]. These are protocol facts, not bugs, and a report must not claim that the tool failed because of a capture problem when the real reason is the protocol.

For automation, the file-based design is convenient. A script can run airodump-ng for a fixed time, verify the capture with tshark, and then invoke aircrack-ng only if the verification passes. Each stage should check its exit status and log its output. Keep values in the form the tools provide, validate before use, and label any reimplementation as educational. See [[Wordlist-Based-Auditing]] for the workflow this supports.

## 9. File formats and evidence handling

Aircrack-ng tools use pcap files, the same format that Wireshark and tcpdump produce. This is a strength because a capture can be opened in several tools without conversion. Airodump-ng writes capture files with a numeric suffix and can rotate them by size or time, which matters on a busy channel. Name files with the network name, channel, BSSID, and date so that a later reader knows what they contain. Store them in a dedicated evidence directory with restricted permissions.

The capture file contains radiotap metadata plus raw 802.11 frames. The EAPOL frames within it are the material for the offline test, and the beacons describe the network's security suite. Because the file is the shared interface between tools, its integrity matters. Record a checksum when a capture becomes evidence, and keep an unmodified copy. Any processing should be done on a working copy so that the original remains untouched. This is standard practice in forensics and is reinforced in `09-Digital-Forensics/`.

Airodump-ng can also write a CSV file of network and client information, and a GPS file if a GPS receiver is connected. These are supplementary outputs; the pcap file is the primary evidence. In a lab, GPS data is unnecessary and should be disabled. The CSV can be useful for automation because it is structured, but it should be treated as untrusted input and validated before use. See [[BSSID-and-Client-Analysis]] for how the displayed information is interpreted.

## 10. Worked lab scenario

Inspect a lab adapter with `iw dev` and `iw list`, recording its mode support and driver. Create a monitor-mode interface with airmon-ng and confirm the mode with `iw dev wlan0mon info`. Survey with airodump-ng, identify your access point, and capture on its channel filtered by BSSID. Use a controlled deauthentication against your own client to produce a handshake, then verify the EAPOL frames with tshark. Run aircrack-ng on the saved file with a dummy wordlist and record the result. Finally, open the same capture in Wireshark and confirm that the frame sequence matches what the tools reported. This exercise makes the architecture concrete and shows how each component contributes a distinct piece of evidence. Record commands and observed values only, never invented output, and restore the interface to managed mode at the end.

## 11. Common mistakes

A common mistake is treating the suite as a single tool with a single command. It is a set of tools with a required sequence, and skipping a step usually produces a misleading result.

Another mistake is assuming the offline tool needs a wireless adapter. It works on a saved file and can run anywhere.

A third mistake is blaming the tool for a hardware limitation. Check `iw list` and the driver before concluding that the software is broken.

## References

- Aircrack-ng Documentation, "Main page" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/. Accessed 2026-11-25.
- Aircrack-ng GitHub repository — Aircrack-ng project, current. https://github.com/aircrack-ng/aircrack-ng. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
