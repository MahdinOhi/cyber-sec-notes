---
title: Capture Analysis
aliases:
  - Wireless Capture Analysis
  - Analysing 802.11 Captures
tags:
  - wireless
  - aircrack-ng
  - analysis
  - wireshark
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Analysis

> [!info]+ Key idea
>
> Capture analysis means reading a saved pcap file with Wireshark or tshark to verify what was recorded. It is the step that turns a collection of frames into evidence you can explain.

## 1. Fundamentals: why analyse a capture

A capture file is the evidence produced by the capture process, as described in [[Packet-Capture-Wireless]], and it is the only artefact from which defensible conclusions can be drawn. Before drawing conclusions from it, an analyst must verify what it contains. Tool status displays are summaries and can be optimistic, as described in [[Airodump-ng]], so independent analysis is the standard expected in this vault. Capture analysis uses Wireshark for a visual view and tshark for structured, scriptable output, as described in [[Capture-Quality]].

Analysis serves several goals, all of which turn raw frames into statements that can be checked by another reader. It verifies that a complete handshake is present, as described in [[Handshake-Concepts]]. It confirms the BSSID, channel, and security suite, as described in [[BSSID-and-Client-Analysis]]. It reveals anomalies such as forged frames or unexpected transmitters, as described in [[Wireless-Monitoring]]. And it builds a narrative of the association sequence that can be written in a report, as described in [[Four-Way-Handshake]].

> [!warning]+ Authorized lab only
>
> Analyse only captures you made in an owned lab or prepared captures with dummy credentials. Handle captures as sensitive data because they contain device identifiers, signal measurements, and verifiers derived from network passwords.

## 2. Tools for analysis

Wireshark provides a graphical dissection of each frame with expandable fields and display filters, as described in [[Wireless-Frames]], which makes it the right tool when you are learning what a field means. It is the best tool for learning frame structure and for following a sequence visually. Tshark is the command-line equivalent, useful for extracting fields into tables, for counting, and for automation in scripts. Both read the same pcap file, so an analyst can move between them freely and use each for the questions it answers best.

```bash
# Open a capture in Wireshark
wireshark lab_capture-01.cap

# List frame types with tshark
tshark -r lab_capture-01.cap -T fields -e frame.number -e wlan.fc.type -e wlan.fc.subtype
```

The `-r` option reads a file, and `-T fields` selects fields with `-e`. Quoting field names exactly matters, because a wrong name produces empty output. Consult the Wireshark display filter reference for the version in use, which is 4.x throughout this series.

### 2.1 Useful display filters

```bash
# Select beacon frames
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' -T fields -e wlan.ssid -e wlan.bssid

# Select EAPOL frames
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e eapol.type

# Select deauthentication frames
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 12' -T fields -e wlan.sa -e wlan.da
```

Subtype 8 is a beacon and subtype 12 is deauthentication, as described in [[Management-Frames]]. The `eapol` filter selects the frames carrying the handshake, as described in [[Four-Way-Handshake]]. These three filters cover most of the verification work in a lab.

## 3. Verifying a handshake

A complete handshake is verified by counting four EAPOL key frames in sequence and confirming that beacons identify the expected BSSID and SSID, which together establish that the right network was captured. A tshark query lists the frames with their key information flags and nonces, which lets the analyst identify messages 1 through 4, as described in [[Four-Way-Handshake]]. A capture with fewer than four should be treated as incomplete for teaching purposes, as described in [[Capture-Quality]].

```bash
# List EAPOL frames with nonces and key information
tshark -r lab_capture-01.cap -Y 'eapol' \
  -T fields -e frame.number -e frame.time_relative -e wlan.eapol.key.nonce -e wlan.eapol.key.key_info
```

The time column shows the short interval between frames, and the nonce and key info fields distinguish the messages. A reader should be able to point to each frame and explain its role, which is the standard expected in a lab report.

### 3.1 Group versus pairwise frames

Not every EAPOL frame belongs to the four-way handshake. The group key handshake produces a two-frame exchange, as described in [[GTK]]. Distinguish them using the EAPOL key type field before counting. Mixing group frames into the count can make a complete capture look correct when it is not, or the reverse.

## 4. Reading the association sequence

A well-ordered capture tells a story that can be read directly from the frame sequence when the protocol states are understood. Beacons advertise the network. A probe request and response may precede authentication. Authentication and association frames establish the MAC relationship, as described in [[Management-Frames]]. Four EAPOL frames establish keys, as described in [[Four-Way-Handshake]]. Encrypted data frames follow, with the Protected Frame bit set, as described in [[Data-Frames]]. Reading this sequence frame by frame is the best way to learn protocol behaviour.

```mermaid
flowchart TD
    BEACON["Beacon frames"] --> PROBE["Probe exchange"]
    PROBE --> AUTH["Authentication"]
    AUTH --> ASSOC["Association"]
    ASSOC --> EAPOL["Four EAPOL frames"]
    EAPOL --> DATA["Encrypted data frames"]
```

The diagram shows the expected order. A capture that jumps from beacon to data without the intermediate steps is suspicious or incomplete, so the sequence should always be read before a conclusion is drawn. A capture with repeated authentication and EAPOL sequences shows reconnects, which may be normal rekeying or a forced deauthentication, as described in [[Deauthentication-Linux]].

### 4.1 Using timestamps

The relative time field in tshark shows how quickly events followed one another, which is the basis for causal reasoning about the exchange. A deauthentication frame followed within a second by authentication, association, and EAPOL frames is strong evidence of a forced reconnect. A new handshake hours later is more likely normal rekeying, as described in [[PMK]]. Timing turns a list of frames into a causal sequence.

## 5. Analysing anomalies

Anomalies are deviations from the expected sequence that warrant investigation before they are reported as findings. A deauthentication frame from a source address that is not the current access point is a candidate attack, as described in [[Deauthentication-Linux]]. A beacon advertising your SSID with an unexpected BSSID is a possible evil twin, as described in [[Evil-Twin-Linux]]. A data frame with the Protected Frame bit unset on a secured network deserves investigation, as described in [[Wireless-Encryption-Linux]].

Sequence numbers help distinguish retransmissions from crafted frames, as described in [[Wireless-Frames]]. A repeated sequence number with the Retry bit set is normal on a busy channel. A deauthentication frame whose sequence number does not fit the access point's progression may be forged. These are leads, not proof, and should be correlated with signal strength from radiotap, as described in [[Packet-Capture-Wireless]].

Radiotap metadata adds another dimension. A frame claiming to come from the access point but with a much stronger signal than its beacons may have been injected locally, as described in [[Aireplay-ng]]. Combining address, sequence, timing, and signal strength is how an analyst builds a defensible conclusion rather than a guess.

## 6. Practical: an analysis workflow on Linux

The following workflow analyses a capture from an owned lab network.

```bash
# Summarise frame types
tshark -r lab_capture-01.cap -T fields -e wlan.fc.type | sort | uniq -c

# List network names and BSSIDs from beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' -T fields -e wlan.ssid -e wlan.bssid | sort -u

# Verify the handshake
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e eapol.type | sort -k 2

# Check for deauthentication frames
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 12' -T fields -e frame.time_relative -e wlan.sa
```

Output depends on the capture and on the tool version and is not reproduced here. Record the values you observe. If the frame type summary shows no management frames, the capture interface was likely on the wrong channel or band, as described in [[Wireless-Channel-Selection]]. If beacons show several SSIDs, neighbouring networks were recorded and filtering by BSSID is needed, as described in [[BSSID-and-Client-Analysis]].

> [!tip]+ Cross-check with Wireshark
>
> After a tshark summary, open the same file in Wireshark and follow the association sequence visually. The two views should agree; a disagreement is a reason to investigate rather than a reason to prefer one.

## 7. Security analysis

Analysis itself is passive and safe, but it exposes the contents of a capture, which may include identifiers from neighbouring networks. Restrict access to the files and define a retention period, as described in [[Wireless-Monitoring]]. In a lab with dummy credentials the exposure is limited, but the professional habit matters.

A report should separate observations from conclusions. Observations include frame counts, addresses, and timestamps. Conclusions are interpretations, such as "the evidence is consistent with a forced reconnect." Stating the limits, such as which channel and time window were covered, prevents overstatement, as described in [[Wireless-Monitoring]].

Verification with an independent tool is a security practice in its own right. A single tool's status indicator is not sufficient evidence, because a wrong channel or a partial write can produce a misleading display, as described in [[Capture-Quality]]. Cross-checking with tshark or Wireshark catches these errors before they reach a report.

## 8. Advanced: automation and evidence handling

Tshark output can be parsed into structured reports with a small script written for the lab. A useful script counts frame types, lists BSSIDs, verifies EAPOL frames, and reports deauthentication sources. Treat parsed values as untrusted, validate field presence, and state the tshark version assumed. A small self-check that compares the number of frames in a tshark summary with the file's frame count guards against parsing mistakes.

For large captures, filter at the tool level rather than reading everything into memory. Use display filters to select only the frames of interest, and process them in a stream. A capture from a busy channel can be large, as described in [[Capture-Quality]], so efficiency matters.

Evidence handling includes preserving an original copy and working on a duplicate so that the original is never modified. Record a checksum when a capture becomes part of a report, and document each processing step so another person can reproduce the analysis. This standard aligns with the digital forensics material in `09-Digital-Forensics/` and with the reporting templates in `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/`.

## 9. A worked analysis session

The learner opens a capture made from an owned access point. First, a tshark summary shows the frame types, confirming that management, control, and data frames are all present. Next, a beacon query lists the SSID and BSSID, which the learner compares with the lab inventory recorded before the exercise. A mismatch here would mean the capture targeted the wrong network, and no later conclusion would be valid. The learner then lists EAPOL frames and identifies messages 1 through 4 by their key information flags and nonces, as described in [[Four-Way-Handshake]].

With the handshake confirmed, the learner follows the association sequence in Wireshark, reading the timestamps between beacons, authentication, association, EAPOL frames, and data. If a deauthentication frame appears before the second handshake, the learner notes the timing and source address, which supports the inference that a reconnect was forced, as described in [[Deauthentication-Linux]]. The learner then checks radiotap signal strength to see whether the deauthentication frame was transmitted locally, as described in [[Aireplay-ng]].

The analysis session ends with a short written analysis: what was captured, how completeness was verified, what sequence was observed, and what anomalies were found. Each statement is tied to a specific frame or query result. The learner records tool versions and file names so the analysis can be repeated. Nothing is invented, and every observation comes from the lab capture file itself.

## 10. Common analysis questions

A frequent question is why a capture shows beacons but no data frames. The likely causes are that no client associated, the client was in power-save mode, or the capture adapter was too far away to receive the higher-rate data frames, as described in [[Managed-Mode]] and [[Capture-Quality]]. Beacons are sent at a basic rate and remain readable at a distance, so their presence does not prove good data coverage.

Another question is why a handshake appears twice. Normal rekeying, roaming, and a controlled deauthentication all produce a second handshake, as described in [[PMK]] and [[Deauthentication-Linux]]. Distinguish them by looking at what preceded the exchange: a disassociation or deauthentication suggests a forced reconnect, while a reassociation suggests roaming. Timing and BSSID complete the picture.

A third question is why a capture contains extra SSIDs. A monitor-mode adapter records every network on the channel, not only the target, as described in [[Packet-Capture-Wireless]]. Filter by BSSID for the analysis and note the extra networks in the report as environmental context, not as findings. Reducing transmit power on the lab access point reduces this noise in future captures.

## 11. Building a baseline from analysis

Analysis of a normal capture creates the baseline used for monitoring, as described in [[Wireless-Monitoring]]. Record the typical number of beacons per minute, the normal rate of deauthentication frames, the expected BSSIDs and SSIDs, and the usual management frame mix. These values become the comparison point for later captures. A baseline built on your own lab is more useful than a generic threshold, because every environment has its own normal behaviour.

A practical baseline table includes the access point's BSSID, channel, SSID, RSN suites, average signal strength at the sensor, and the frame subtype counts over a fixed interval. Rebuild it after any configuration change, and date each version. This makes a later change visible as a difference rather than a vague suspicion. The method is part of the defense programme described in [[Wireless-Defense-Linux]].

For automation, store the baseline as structured data produced by tshark, and compare a new capture against it with a small script. Validate the fields before comparing, and treat the values as untrusted. A report based on a baseline comparison should state the time window and coverage, because an unmonitored channel is not covered by the baseline, as described in [[Wireless-Monitoring]].

## 12. Common mistakes

A common mistake is trusting a tool status message instead of verifying the file. Always confirm EAPOL frames with tshark.

Another mistake is counting EAPOL frames without distinguishing group key frames from the four-way handshake.

A third mistake is reporting an anomaly from a single frame. Correlate address, timing, sequence number, and signal strength before concluding an attack, and compare with a baseline where one exists.

A fourth mistake is analysing a capture without first confirming which channel and band it covers. Every conclusion is limited to what was actually observed.

## References

- Wireshark Documentation, "IEEE 802.11" and "EAPOL" display filter references — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
