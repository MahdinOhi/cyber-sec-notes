---
title: Aircrack-ng Overview
aliases:
  - Aircrack-ng Suite
  - Aircrack
tags:
  - wireless
  - aircrack-ng
  - tool
  - overview
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Aircrack-ng Overview

> [!info]+ Key idea
>
> Aircrack-ng is a suite of command-line tools for auditing 802.11 networks: capturing frames, injecting frames, and testing captured handshakes against wordlists. Every use in this series targets an access point you own or a prepared capture.

## 1. Introduction and purpose

Aircrack-ng is a suite of tools for auditing wireless networks. It can put an adapter into monitor mode, capture 802.11 frames, inject crafted frames, and test captured handshakes against candidate passwords. It is one of the most widely known wireless security tools and is included in security distributions such as Kali Linux, which is why understanding it is valuable both for auditing and for recognising how such tools are used. The suite is used both for legitimate security testing of owned networks and, unfortunately, for unauthorized attacks, which is why this series frames every exercise around an owned access point or an isolated lab.

The suite is not a single program. It is a collection of tools that work together, each with a narrow purpose. Airmon-ng prepares interfaces, airodump-ng captures and displays networks and clients, aireplay-ng injects frames, and aircrack-ng performs the offline password test. Other tools handle decryption of captured traffic, GPS tagging, and scripted execution. The architecture is described in [[Aircrack-ng-Architecture]].

The purpose of learning Aircrack-ng in this vault is not to memorise commands, because tools change between versions while the underlying protocol concepts remain stable and portable. It is to understand the wireless capture process, the WPA2 four-way handshake, and the difference between capturing a handshake and recovering a password. Those concepts are developed in [[Wireless-Frames]], [[Four-Way-Handshake]], and [[Handshake-Concepts]]. With that understanding, the tools become understandable mechanisms rather than magic.

> [!warning]+ Authorized use only
>
> Use Aircrack-ng only against an access point you own or a prepared capture with dummy credentials. Never target third-party wireless networks, never collect real credentials, and never use leaked password databases. Work in an isolated lab with low transmit power.

## 2. History, maintainers, and project status

The original Aircrack project began in 2001 as a tool for recovering WEP keys. It was later replaced by Aircrack-ng, a rewrite that expanded the toolset and improved WPA support. The project is maintained by a community of developers and is released under an open-source licence. It remains actively used and updated, though the pace of development reflects the maturity of the 802.11 protocols it targets. This series assumes Aircrack-ng 1.7.x, which is a current stable line; syntax can differ in older releases, so check the version with `aircrack-ng --help` and the official documentation before relying on a command.

The project's focus has shifted over time. WEP key recovery, once the main use case, is now of historical interest because WEP is deprecated. Current use focuses on capturing WPA2 handshakes and testing passwords against them. WPA3-SAE changes the workflow because the offline test does not apply, a limitation documented in [[WPA3-Limitations]]. An auditor who understands this history will not apply an obsolete workflow to a modern network.

Official project resources are listed in the References section: the project website, the documentation wiki, and the source repository. Use these rather than random tutorials, because command syntax and driver requirements change between versions. The maintainers emphasise that the tools are for auditing networks you are authorized to test.

## 3. Installation, dependencies, and official sources

On Kali Linux, Aircrack-ng is preinstalled. On Ubuntu 24.04 it can be installed from the repository:

```bash
# Install the Aircrack-ng suite on Ubuntu 24.04
sudo apt update
sudo apt install -y aircrack-ng

# Confirm the installed version
aircrack-ng --help | head -n 5
```

The exact help text varies by version, so record what your system displays rather than assuming output. The package pulls in the individual tools such as airmon-ng, airodump-ng, aireplay-ng, and aircrack-ng. Optional dependencies support GPS integration and scripting. Building from source is possible from the official repository but is only necessary when a distribution package is unavailable or outdated; follow the project's build instructions in that case.

Hardware is the important dependency. A wireless adapter must support monitor mode and, for injection, packet injection. Support depends on the chipset and the Linux driver, not merely the brand of the device. Check with `iw list` and consult the project's compatibility documentation, as described in [[Driver-Compatibility]]. Without a compatible adapter, the software installs but cannot capture or inject effectively.

Official sources are the project website and documentation wiki. The source repository hosts the code and issue tracker, which are useful for understanding known problems and current behaviour. The official docs are the authority for command syntax. This note summarises the concepts; for exact flags, consult the official reference for the version you have installed.

## 4. Architecture and internal working

The suite follows the Linux wireless stack. An adapter in monitor mode delivers frames to userspace through the cfg80211 and mac80211 layers, which are described in [[IEEE-802.11-Linux]]. Airodump-ng reads these frames and builds its display. Aireplay-ng writes crafted frames back to the interface, which the driver transmits if it supports injection. Aircrack-ng works offline on a saved capture file and does not need a wireless adapter at all.

```mermaid
flowchart TD
    HW["Wireless adapter and driver"] --> MON["Monitor mode interface"]
    MON --> CAP["Airodump-ng capture"]
    CAP --> FILE["Capture file"]
    FILE --> ACR["Aircrack-ng offline test"]
    INJ["Aireplay-ng injection"] --> MON
    MON --> SURVEY["Airodump-ng survey display"]
```

The diagram shows the flow. Hardware and driver provide frames, airodump-ng records them, and aircrack-ng analyses the saved file. Injection travels in the opposite direction through the same interface. This separation explains why capture and injection are distinct capabilities, described in [[Driver-Compatibility]].

A capture file is the central artefact. Airodump-ng writes captures in pcap format, which Wireshark and tshark can read, as described in [[Packet-Capture-Wireless]]. The same file can be analysed for frame structure, for client behaviour, and for handshake completeness. Keeping a clean, well-labelled capture is more valuable than running many tools, because it is the evidence from which all conclusions are drawn.

## 5. Components of the suite

The main components are listed below with their purpose.

| Tool | Purpose |
|---|---|
| airmon-ng | Manage monitor mode and check for conflicting processes |
| airodump-ng | Capture frames and display access points and clients |
| aireplay-ng | Inject frames for testing and to trigger reconnections |
| aircrack-ng | Test captured handshakes against wordlists offline |
| airdecap-ng | Decrypt capture files when keys are known |
| airbase-ng | Create a software access point for lab use |
| airgraph-ng | Produce graphs from capture data |
| airtun-ng | Create a virtual tunnel interface for advanced testing |

Each tool has a dedicated note in this directory where its behaviour matters. Airmon-ng is described in [[Airmon-ng]], airodump-ng in [[Airodump-ng]], aireplay-ng in [[Aireplay-ng]], and the offline tool in [[Aircrack-ng-Tool]]. The overview note does not repeat their full option lists; it explains how they fit together.

Supporting concepts have their own notes: [[Monitor-Mode]], [[Managed-Mode]], [[Wireless-Interface-Inspection]], [[Packet-Capture-Wireless]], [[Handshake-Concepts]], [[Capture-Analysis]], [[Wireless-Channel-Selection]], [[BSSID-and-Client-Analysis]], and [[Capture-Quality]]. The security notes [[WPA2-Security]] and [[WPA3-Limitations]] explain what the tool can and cannot do against each protocol. Troubleshooting notes cover [[Troubleshooting-Aircrack]], [[Driver-Compatibility]], and [[Monitor-Mode-Problems]].

## 6. The wireless capture process

A typical audit of an owned access point follows a sequence. First, inspect the interfaces and identify a compatible adapter, as described in [[Wireless-Interface-Inspection]]. Second, enable monitor mode with airmon-ng, described in [[Airmon-ng]]. Third, survey the air with airodump-ng to identify the target BSSID and channel, described in [[Airodump-ng]] and [[Wireless-Channel-Selection]]. Fourth, capture on the correct channel filtered to the BSSID. Fifth, if a client is already connected, use a controlled deauthentication in the lab to trigger a new handshake, described in [[Deauthentication-Linux]]. Sixth, verify that the capture contains all four EAPOL frames, described in [[Handshake-Concepts]]. Seventh, run the offline test with a wordlist you control, described in [[Wordlist-Based-Auditing]].

```bash
# A representative sequence on an owned lab network
iw dev
sudo airmon-ng start wlan0
sudo airodump-ng wlan0mon
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_capture
aircrack-ng lab_capture-01.cap -w /path/to/dummy_wordlist.txt
```

The BSSID and channel are examples and must be replaced with values from your own lab. The wordlist must be one you created with dummy values, never a leaked database or real passwords. The output of each command depends on the environment and version and is not reproduced here; record what you observe. Every step should be verified before moving to the next, because a wrong channel or an incomplete handshake is the most common reason a workflow fails. See [[Capture-Quality]].

## 7. Capturing a handshake versus recovering a password

This distinction is central to understanding Aircrack-ng. Capturing a handshake is a passive act: a monitor-mode adapter records the four EAPOL frames exchanged when a client associates. Those frames contain the nonces, MAC addresses, and integrity checks, but they do not contain the password. Anyone within radio range of a client association can capture them, and the victim cannot detect the capture.

Recovering a password is a different process. It happens offline, on the analyst's own machine, and works only for pre-shared key networks such as WPA2-Personal. For each candidate password, the tool derives a PMK from the password and the SSID, derives a PTK from the captured nonces and addresses, and checks whether the result reproduces the recorded integrity check. A match proves the candidate was correct. This process can test many guesses quickly because it never interacts with the network. See [[PMK]], [[PTK]], and [[Wordlist-Based-Auditing]].

The practical consequence is that key quality decides the outcome. A captured handshake against a network with a long random password will not yield the password in any reasonable time. A weak password will fall quickly. WPA3-SAE removes the offline verifier entirely, so the recovery step does not apply, as described in [[WPA3-Limitations]]. An auditor who confuses capture with recovery will misreport findings, so reports should state exactly what was obtained: a capture, a confirmed handshake, or a recovered dummy password.

## 8. CLI conventions and important options

The tools follow standard Linux command-line conventions. Options are single letters preceded by a dash, or long forms preceded by two dashes. Most tools print a help message with `--help` or when invoked without arguments. Learn the help output rather than memorising third-party examples, because defaults differ between versions.

For airodump-ng, the important options are `-c` to lock a channel, `--bssid` to filter one access point, `-w` to set the output file prefix, and `--write-interval` to control how often data is flushed. For aireplay-ng, `--deauth` sends deauthentication frames, `-a` names the access point, and `-c` names a client. For aircrack-ng, `-w` supplies a wordlist file and the positional argument is the capture file. Each option is explained in its dedicated note.

Privileges matter. Enabling monitor mode and injecting frames require root, typically through `sudo`. Running aircrack-ng on a saved capture does not require root. This distinction is useful: offline analysis can be done on a separate machine without a wireless adapter. Commands should be run only in the lab, and the required privileges should be explained in any report.

> [!tip]+ Check the help for your version
>
> Run `toolname --help` before a lab exercise and record the version. Syntax such as long option names and defaults can change between releases, and a command copied from an old tutorial may fail.

## 9. Common workflows and output formats

The most common workflow is targeted capture and offline testing on a WPA2-Personal lab network, described in [[Wordlist-Based-Auditing]]. A second workflow is pure monitoring, where airodump-ng surveys channels and records metadata without attempting recovery, described in [[Wireless-Monitoring]]. A third workflow is capture analysis, where a saved file is opened in Wireshark or processed with tshark to verify frame structure, described in [[Capture-Analysis]].

Output formats differ by tool. Airodump-ng produces a live terminal display and pcap capture files. Aireplay-ng prints status lines about transmission. Aircrack-ng prints progress and a result when a key is found or when the wordlist is exhausted. Capture files are the durable output and should be named with the network, date, and channel. Store them with restricted permissions because they contain identifiers and captured frames.

A report built from Aircrack-ng work should include the tool version, the adapter and driver, the target BSSID and channel, the capture file name, evidence that the handshake was complete, the wordlist source and size, and the result. It should distinguish a confirmed finding from a failed attempt. This structure is supported by the reporting templates in `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/`.

## 10. Troubleshooting and performance

Common problems are a missing monitor-mode interface, an adapter that cannot inject, a capture on the wrong channel, and an incomplete handshake. Each has a dedicated note: [[Monitor-Mode-Problems]], [[Driver-Compatibility]], [[Wireless-Channel-Selection]], and [[Capture-Quality]]. The general troubleshooting method is to check each stage in sequence rather than guessing: confirm the interface mode, confirm the channel, confirm beacons are received, and confirm EAPOL frames are present.

Performance depends on the adapter, the driver, and the environment. A busy channel produces many frames, so filters by BSSID reduce disk use and make analysis faster. Offline testing speed depends on the CPU and on the hash rate of the tool, and it is limited by the deliberate cost of the password derivation. Using a GPU is a different toolchain and is outside the scope of the suite. Keep wordlists small in the lab and use only dummy passwords.

## 11. Security limitations and alternatives

The suite cannot break strong cryptography. It recovers weak pre-shared keys from captured handshakes, which is a different claim. It does not apply to WPA3-SAE in the same way, as described in [[WPA3-Limitations]], and it does not help against enterprise authentication where there is no shared password, as described in [[802.1X-Linux]]. It also cannot detect passive capture, which leaves no trace. These limits should be stated in every report.

Alternatives exist for specific tasks. Wireshark and tshark provide deeper protocol analysis of capture files, as described in [[Capture-Analysis]]. Hashcat can perform faster offline testing with GPU acceleration when given the correct hash format, but that belongs in the password tools domain. Commercial wireless intrusion detection systems provide monitoring at scale, as described in [[Wireless-Monitoring]]. The right tool depends on the question being asked.

Ethical use is the overriding limitation. The tools are dual-use, and the difference between an audit and an attack is authorization. Every example in this directory assumes an owned access point, an isolated lab, prepared captures, and dummy credentials. That boundary is not a formality; it is what makes the knowledge legitimate to learn and apply.

## 12. A complete worked lab

The following scenario ties the tools together on an owned access point. Snapshot the lab first, use a long dummy pre-shared key, and keep transmit power low. The purpose is to observe each stage and record what actually happens, not to obtain a real password.

Stage one is inspection. Run `iw dev` to list interfaces and `iw list` to confirm monitor mode and injection support. Record the adapter name, driver, supported bands, and interface modes. If the adapter cannot enter monitor mode, stop here and consult [[Driver-Compatibility]], because no later step will succeed. Write these values into the lab notes before proceeding.

Stage two is preparation. Stop any service that controls the interface, then run airmon-ng to create a monitor-mode interface, as described in [[Airmon-ng]]. Confirm with `iw dev wlan0mon info` that the type is monitor. If a conflicting process reappears, follow the troubleshooting steps in [[Monitor-Mode-Problems]]. A monitor-mode interface that repeatedly reverts to managed mode is usually a network manager conflict, not a hardware failure.

Stage three is survey and targeting. Run airodump-ng briefly to find your access point, then identify its BSSID, channel, and signal strength, as described in [[Airodump-ng]]. Lock the capture interface to that channel and filter by BSSID. A common error is to leave the interface hopping; the short EAPOL exchange can be missed entirely, as explained in [[Wireless-Channel-Selection]]. Confirm the tuning with `iw dev wlan0mon info` before starting the long capture.

Stage four is capture. Start airodump-ng with a file prefix and wait for a client to associate. If no client connects, use a small number of deauthentication frames against your own client, as described in [[Deauthentication-Linux]]. Verify with tshark that four EAPOL frames were recorded, as described in [[Handshake-Concepts]]. Do not proceed to the offline test until this verification passes. A capture that looks complete in the tool display but lacks EAPOL frames is not usable.

Stage five is the offline test. Run aircrack-ng against the saved capture with a small wordlist you created, containing the dummy password and several wrong guesses. Record the result. Then repeat with a long random dummy password and observe that the test fails within the same wordlist. This pair demonstrates that the tool tests passwords rather than breaking encryption, which is the central lesson of [[Handshake-Concepts]] and [[Wordlist-Based-Auditing]].

Stage six is verification and cleanup. Confirm the client is still associated with the expected BSSID and that the security suite is unchanged. Stop the monitor-mode interface, restore the managed configuration, and remove temporary files or leave them in a clearly labelled evidence folder. Record the commands used and the tool versions. This closes the lab and leaves the environment in a known state, as required by the vault's lab discipline.

## 13. Verification and knowledge check

Verification in this suite is about evidence, not trust in a tool's status message. Confirm the interface mode with `iw`, the channel with `iw`, the presence of EAPOL frames with tshark, and the advertised security suite with a beacon capture. Each check is quick and each prevents a common error. A report should state that these checks were performed, because a conclusion based on an unverified capture is not reliable.

A useful self-test for a learner is to answer four questions from their own lab notes. What is the difference between a handshake capture and a recovered password? Why must the capture interface be locked to the access point's channel? Which field in the beacon tells you whether a network is WPA2 or WPA3? Which control stops the offline test from succeeding? The answers should be supported by evidence from the captures, not by memory of a tutorial. If any answer cannot be backed by an observation, revisit that stage of the lab.

The same questions form the basis of a professional report. A finding should state what was captured, how completeness was verified, what was tested offline, and what the result means. It should also state what was not attempted and why, such as not applying a WPA2 workflow to a WPA3 network. This completeness is what separates a careful audit from a collection of command output.

## 14. Automation and integration

Aircrack-ng tools are command-line programs, so they integrate naturally with scripts. A common pattern is a shell script that runs airodump-ng for a fixed time, uses tshark to verify that EAPOL frames are present, and only then invokes aircrack-ng. This guard prevents the most common failure, which is running an offline test against an incomplete capture. Keep the script simple, check each tool's exit status, and write results to a clearly labelled directory. Use only dummy wordlists and captures from your own lab.

Python can be used for more detailed analysis of capture files with a library such as dpkt or Scapy, as described in [[Capture-Analysis]]. When writing such code, validate frame lengths and treat parsed values as untrusted data. Educational reimplementations of key derivation are useful for learning but must be labelled as such and must never be used against real networks. A small self-check that compares a derived integrity value with one from a known capture confirms correctness.

Integration with Wireshark and tshark is especially valuable because those tools give precise field-level views of the same capture file, as described in [[Packet-Capture-Wireless]]. A report can include a tshark summary of EAPOL frames alongside the aircrack-ng result, so a reader can see both the evidence and the test outcome. This is more convincing than a single line of tool output and matches the evidence standards of this vault.

## References

- Aircrack-ng Documentation, "Main page" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Aircrack-ng GitHub repository — Aircrack-ng project, current. https://github.com/aircrack-ng/aircrack-ng. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Kali Linux Documentation, "Aircrack-ng" — Offensive Security, current. https://www.kali.org/tools/aircrack-ng/. Accessed 2026-11-25.
