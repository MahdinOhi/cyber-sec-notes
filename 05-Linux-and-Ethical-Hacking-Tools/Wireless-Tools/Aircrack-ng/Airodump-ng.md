---
title: Airodump-ng
aliases:
  - airodump-ng tool
  - Wireless Capture Tool
tags:
  - wireless
  - aircrack-ng
  - capture
  - tool
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Airodump-ng

> [!info]+ Key idea
>
> Airodump-ng is the capture and survey tool of the Aircrack-ng suite. It lists access points and clients, writes pcap capture files, and reports whether a handshake was seen.

## 1. Introduction and purpose

Airodump-ng is a packet capture tool for 802.11 networks that turns a monitor-mode interface into both a live network survey and a source of durable capture files. It puts a monitor-mode interface to work by capturing frames, displaying a live table of access points and clients, and writing those frames to a capture file for later analysis. It is the tool that produces the evidence used by the rest of the suite, as described in [[Aircrack-ng-Architecture]] and [[Packet-Capture-Wireless]].

Unlike a passive scanner that only lists names, airodump-ng records raw frames with radiotap metadata. That means the same capture can be reopened in Wireshark, analysed with tshark, or passed to aircrack-ng, as described in [[Capture-Analysis]]. The quality of the capture determines the quality of everything downstream, so understanding this tool is central to a successful lab.

Airodump-ng is used both for surveying, where it hops channels to find networks, and for targeted capture, where it locks to one channel and one BSSID to record a complete exchange, as described in [[Wireless-Channel-Selection]] and [[BSSID-and-Client-Analysis]].

> [!warning]+ Authorized lab only
>
> Survey and capture only networks you own or are authorized to assess. A capture may contain neighbouring traffic, so reduce transmit power and filter by BSSID. Never capture from third-party networks.

## 2. History and project status

Airodump-ng has been part of Aircrack-ng since the project's early expansion beyond WEP. It replaced older capture utilities and became the standard way to gather frames for WPA and WPA2 auditing. It remains actively maintained, and this note assumes Aircrack-ng 1.7.x. Consult the official documentation for exact option names in your version, because defaults and display fields have changed between releases.

The tool's role has remained stable while the protocols changed. It captured WEP data frames in the past and now captures WPA2 handshakes. Its display still shows the same core columns: BSSID, power, channel, encryption, and SSID. This continuity makes it a good tool to learn deeply, because the knowledge applies across generations.

## 3. Syntax and important options

Airodump-ng is run with a monitor-mode interface and optional filters.

```bash
# Survey all supported channels briefly
sudo timeout 25 airodump-ng wlan0mon

# Lock to one channel
sudo airodump-ng wlan0mon -c 6

# Filter one access point and write a capture
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_capture

# Write a capture with frequent updates
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_capture --write-interval 1
```

The positional argument is the monitor-mode interface name, described in [[Monitor-Mode]]. The `-c` option locks the channel, which is essential for capturing a short exchange, as described in [[Wireless-Channel-Selection]]. The `--bssid` option filters to one access point, as described in [[BSSID-and-Client-Analysis]]. The `-w` option sets the output file prefix, and `--write-interval` controls how often data is flushed to disk, which reduces the risk of losing the end of a capture.

Privileges are required because the tool reads raw frames from the interface, so use `sudo`. The tool does not inject frames, so it does not cause any network change. It does, however, record everything within range on the tuned channel, which is why filtering and physical containment matter.

### 3.1 Option summary

| Option | Purpose |
|---|---|
| `-c CHANNEL` | Lock to one channel |
| `--bssid ADDRESS` | Filter to one access point |
| `-w PREFIX` | Set the capture file prefix |
| `--write-interval N` | Flush data every N seconds |
| `-b MODE` | Restrict to a band, such as a or g |
| `--encrypt SUITE` | Filter by encryption suite |

The exact names and behaviour should be confirmed with `airodump-ng --help`, because option spelling has changed between versions. Output varies by version and hardware and is not reproduced here; record what your own lab displays.

## 4. Reading the display

The upper section of the display lists access points. Each row shows the BSSID, received power, data frame count, channel, encryption, and SSID. The BSSID is the access point's radio address, described in [[BSSID]]. Power is a signal strength indicator, where values closer to zero are stronger. The data count helps identify an active network. The channel comes from the beacon's DS Parameter Set, described in [[Channels-Linux]]. The encryption column reports the suite, and the SSID is the network name, described in [[SSID]].

The lower section lists clients associated with or probing for networks. Each row shows the client MAC address, the BSSID it is associated with, power, and frames sent. A client associated with your BSSID is the one whose handshake you can capture. A client whose BSSID is shown as "not associated" is probing, as described in [[Management-Frames]]. The client address is needed for a directed deauthentication, as described in [[Aireplay-ng]].

A status line at the bottom of the display reports the capture state and may indicate that a handshake was detected. This is useful but must be verified independently with tshark, because the indicator can be optimistic, as described in [[Handshake-Concepts]]. Never run an offline test based solely on the tool's status message.

### 4.1 Understanding power values

Power values are negative numbers in dBm when radiotap metadata is available. A value near minus thirty is strong, and minus eighty is weak. Comparing power between two access points with the same name helps detect an evil twin, as described in [[Evil-Twin-Linux]]. The exact scale depends on the driver and is reported in radiotap, described in [[Capture-Analysis]].

## 5. Internal working

Airodump-ng reads frames delivered by the monitor-mode interface through cfg80211 and mac80211, as described in [[Aircrack-ng-Architecture]]. It parses each frame's addresses, type, and information elements to build the display. When channel hopping is enabled, it retunes the interface on a timer, sampling each channel briefly. When a channel is locked with `-c`, it stays there, which is why a locked channel is required for a complete capture.

The tool writes frames to disk in pcap format as they arrive. The `--write-interval` option controls flushing, which matters if a capture is stopped abruptly. Capture files grow quickly on a busy channel, so filtering by BSSID is important for disk management, as described in [[Capture-Quality]]. The file is the durable evidence, and it should be named with the network, channel, and date.

```mermaid
flowchart TD
    MON["Monitor interface"] --> READ["Read frames with radiotap"]
    READ --> PARSE["Parse addresses and elements"]
    PARSE --> DISPLAY["Live AP and client table"]
    PARSE --> FILE["Pcap capture file"]
    FILE --> VERIFY["Verify with tshark"]
```

The diagram shows the two outputs: a live display and a saved file. The display helps you choose a target, and the file is what later tools analyse. Understanding both prevents the common mistake of treating the display as the result.

## 6. Practical: a targeted capture

The following sequence uses an owned access point and a client you control. It assumes a monitor-mode interface prepared as described in [[Airmon-ng]].

```bash
# Step one: survey to identify the lab network
sudo timeout 20 airodump-ng wlan0mon

# Step two: lock to the lab channel and BSSID
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_capture --write-interval 1
```

Replace the sample BSSID and channel with your own values. While the capture runs, associate a client with the lab access point. If no client connects, use a small controlled deauthentication against your own client, as described in [[Deauthentication-Linux]]. Stop the capture with Ctrl-C after the handshake appears.

```bash
# Verify the capture contains EAPOL frames
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e frame.time_relative
```

Four EAPOL frames are expected for a complete handshake. Fewer means the capture is incomplete and cannot be tested offline, as described in [[Capture-Quality]]. Record the observed output rather than inventing it.

> [!tip]+ Lock the channel
>
> Channel hopping during a survey is useful, but hopping during a handshake capture can miss the short exchange. Lock to the access point's channel before starting the long capture.

## 7. Security analysis

Airodump-ng is passive; it does not transmit. This makes its use difficult to detect, which is why authorization is the controlling boundary. A capture contains identifiers from every device within range on the channel, so neighbouring traffic may be present. Restrict file permissions and filter by BSSID to limit what is collected, as described in [[Wireless-Monitoring]].

The display's encryption column is a useful audit signal. A network advertising WEP or TKIP is using a deprecated protocol, which is a finding to report and remediate on an owned access point, as described in [[Wireless-Defense-Linux]]. However, the column is a summary and should be confirmed with the RSN element in a beacon, as described in [[Wireless-Encryption-Linux]]. Do not report a finding based on a display label alone.

A capture can be misleading if the interface is on the wrong channel or band. A dual-band access point has two BSSIDs, as described in [[BSSID]], and a client may be on the one you are not capturing. Verify the frequency in radiotap metadata and the BSSID in the display before concluding that no handshake occurred. See [[Capture-Quality]].

## 8. Advanced: capture quality and automation

Airodump-ng can rotate capture files by size or time, which matters on a busy channel. Large files are harder to analyse and can fill a disk, so a short capture filtered to one BSSID is usually better than a long unfiltered one. The quality of a capture is measured by completeness of the handshake and by the presence of radiotap metadata, as described in [[Capture-Quality]].

For automation, airodump-ng can be run for a fixed time with `timeout`, and its CSV output can be parsed for network summaries. The CSV is structured, but it should be treated as untrusted input and validated before use. A small script can check that the expected BSSID appears and that the capture file exists before proceeding. This guard is useful in a repeatable lab sequence.

Analysis of the saved capture with tshark gives precise field-level evidence, as described in [[Capture-Analysis]]. A report can include both the airodump-ng display values and a tshark summary, which makes the evidence easier for a reader to verify. The two views should agree; a disagreement is a reason to investigate, not to pick one.

## 9. A worked survey and capture session

A learner first runs a short survey with `sudo timeout 20 airodump-ng wlan0mon`. The display shows several networks, including the lab access point. The learner records its BSSID, channel, power, and encryption from the display, and identifies the client MAC address in the lower section. If a second network with the same name appears, the learner checks whether it belongs to the lab; an unexpected BSSID is investigated as described in [[Rogue-Access-Points-Linux]]. This survey produces the values that all later commands depend on.

Next, the learner locks the capture to the lab channel and BSSID with `-c` and `--bssid`, sets a file prefix with `-w`, and uses `--write-interval 1`. While the capture runs, a controlled deauthentication against the lab client causes a reconnect. The learner watches the status line for a handshake indication but does not trust it. After stopping the capture, tshark confirms that four EAPOL frames are present. If they are not, the learner checks the channel, the band, and the client association before repeating, as described in [[Capture-Quality]].

The learner then opens the same file in Wireshark and compares the frame sequence with the airodump-ng status. Beacons from the expected BSSID, an authentication and association exchange, and four EAPOL frames should appear in order, as described in [[Four-Way-Handshake]]. This cross-check turns a collection of frames into a narrative that can be explained in a report. Finally, the capture file is named with the network, channel, and date, and its permissions are restricted.

This session is the core practical exercise of the Aircrack-ng directory. Repeating it until each step is familiar builds both tool skill and protocol understanding. The learner should record every command and every observed value, and should label any illustrative output as such. Invented output has no place in a lab report.

## 10. Display fields in detail

The BSSID column is a hardware address and the most reliable identifier, as described in [[BSSID]]. The power column is derived from radiotap and indicates signal strength, which helps locate a transmitter. The beacons column counts beacon frames and reveals the beacon interval. The data column counts data frames and indicates activity. The channel column comes from the beacon's DS Parameter Set. The encryption column summarises the advertised suite, and the SSID is the network name.

The client section shows the station MAC address, the BSSID it is associated with, its power, and the number of frames it sent. A client shown with a BSSID matching your access point is associated and can produce a handshake. A client shown as not associated is probing, which is normal behaviour described in [[SSID]]. Note that modern operating systems may use random addresses when probing, as described in [[BSSID]], so a changing client address is not necessarily an attack.

The status line at the bottom reports the interface, channel, elapsed time, and whether a handshake was captured. It may also report the number of files written and their sizes. These values help manage a capture but are not evidence on their own. The evidence is the capture file, which must be verified independently. See [[Handshake-Concepts]] for the verification procedure.

## 11. Common mistakes

A common mistake is leaving channel hopping enabled while capturing a handshake. The exchange is short and can be missed. Lock the channel with `-c`.

Another mistake is using the original interface name after airmon-ng created a new one. Confirm the monitor interface with `iw dev` first, as described in [[Airmon-ng]].

A third mistake is trusting the tool's handshake indicator without verifying EAPOL frames with tshark. The indicator can be optimistic, as described in [[Handshake-Concepts]], so always confirm before running an offline test.

A fourth mistake is capturing a dual-band network on only one band. Each radio has a distinct BSSID, so confirm which band the client actually uses before concluding a handshake is missing.

## References

- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" and "IEEE 802.11" dissector references — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
