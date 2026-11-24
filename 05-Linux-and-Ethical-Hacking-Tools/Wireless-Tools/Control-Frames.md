---
title: Control Frames
aliases:
  - 802.11 Control Frames
  - WiFi Control Frames
tags:
  - wireless
  - frames
  - control
  - mac
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Control Frames

> [!info]+ Key idea
>
> Control frames manage the shared radio medium and acknowledge successful delivery. They carry no user data, but they are essential to understanding reliability, hidden-node problems, and why injecting a single acknowledgement can be enough to manipulate traffic.

## 1. Fundamentals: why control frames exist

Wireless communication is half-duplex and shared. A station generally cannot transmit and listen at the same time on the same channel, and every device within range shares the same airwaves. Without coordination, two stations would transmit at once and corrupt each other's frames. Control frames provide the coordination and the feedback that make the link reliable.

The main control frames are Request to Send (RTS), Clear to Send (CTS), Acknowledgement (ACK), Power Save Poll (PS-Poll), and Block Acknowledgement (BlockAck). Each has a specific job. RTS and CTS reserve the medium. ACK confirms that a unicast frame arrived intact. PS-Poll asks an access point to send a buffered frame to a sleeping station. BlockAck acknowledges many frames at once.

Control frames are short. An ACK frame, for example, is only a few bytes long plus the Frame Check Sequence. Their brevity matters because they are sent at a basic, reliable data rate so that all stations can hear them. The general frame layout is described in [[Wireless-Frames]].

For security work, control frames matter for two reasons. First, they are unauthenticated in the original standard, so they can be forged. Second, Aireplay-ng uses a forged ACK-like mechanism and other control frames in some injection tests, so understanding them makes those tools less mysterious. The injection tools are covered in [[Aireplay-ng]].

> [!warning]+ Authorized lab only
>
> Transmit control frames only on an isolated lab network or against an access point you own. Injecting frames toward third-party networks is illegal and is outside the scope of this series.

## 2. Request to Send and Clear to Send

RTS and CTS solve the hidden node problem. Imagine two stations on opposite sides of an access point. Each can hear the access point but not the other. Both might send at once, and the access point would receive a corrupted mix. With RTS/CTS, a station first sends a short RTS frame announcing how long it wants to transmit. The access point replies with a CTS frame that all nearby stations can hear, reserving the medium for that duration. Other stations then defer.

The RTS and CTS frames carry a duration field, which is the Duration or ID field of the frame header. Stations that overhear the exchange set their network allocation vector, a timer that tells them how long the medium is reserved. This is a form of virtual carrier sense, complementing the physical carrier sense where a station simply listens for energy.

RTS/CTS is not enabled for every frame because it adds overhead. It is typically configured with a threshold: frames smaller than the threshold are sent directly, and larger frames use the handshake. On a quiet home network you may see few RTS/CTS frames. On a busy network with hidden nodes, they become common.

An attacker can abuse this mechanism. A forged CTS frame with a long duration can silence other stations, because they defer for the reserved time. This is sometimes called a CTS-to-self attack when a station sends a CTS to its own address to reserve the medium. The effect is a denial of service limited to the radio range of the attacker. Detection looks for CTS frames from unexpected sources or with implausible durations, which is part of [[Wireless-Monitoring]].

## 3. Acknowledgement frames

The ACK frame confirms unicast delivery. After receiving a data frame addressed to it, the receiver waits a short interframe space and sends an ACK. If the sender does not receive the ACK within a timeout, it retransmits. This is the reliability mechanism that makes wireless links usable despite a noisy medium.

The ACK contains the receiver address, which is the address of the station that sent the original frame. It also carries a Frame Check Sequence. There is no sequence field in a basic ACK; the sender infers which frame was acknowledged from the timing and the address. Block Acknowledgement extends this by carrying a bitmap of sequence numbers, acknowledging many frames at once.

Broadcast and multicast frames are not acknowledged. This is an important asymmetry: a broadcast frame has no reliability guarantee. Management frames such as beacons are broadcast, so they can be missed without retransmission. This is one reason a beacon gap is not necessarily malicious.

Because ACKs are unauthenticated, a receiver can be tricked into believing a frame was delivered when it was not. An attacker who can send an ACK faster than the legitimate receiver can cause a sender to stop retransmitting, effectively dropping the frame. This requires precise timing and is mostly of research interest, but it illustrates the trust placed in control frames.

Injection tests sometimes rely on ACK behaviour. When Aireplay-ng sends a crafted frame and observes an ACK from the access point, that confirms the injection worked. Otherwise the tool retries. Reading the ACK in a capture is therefore a practical verification step. See [[Aireplay-ng]] and [[Driver-Compatibility]].

## 4. Power Save Poll

Power Save Poll is used when a station sleeps to save battery. The access point buffers frames addressed to a sleeping station and advertises them in a Traffic Indication Map inside beacons. When the station wakes, it sends a PS-Poll frame to request one buffered frame. The access point replies with a data frame and another flag indicating whether more are buffered.

The PS-Poll frame carries the association identifier of the station in the Duration or ID field. This is one of the few cases where that field is not a duration. The access point uses the identifier to find the correct buffer. Association identifiers are assigned during association, as described in [[Management-Frames]].

A forged PS-Poll can cause an access point to release buffered frames to the wrong station, which is a privacy concern on an unencrypted network. On a secured network the frames remain encrypted, so the impact is limited. Modern standards introduced more efficient power-save mechanisms, but PS-Poll still appears in captures from older clients.

## 5. Technical internals: control frame structure

All control frames share the standard frame structure but use a reduced header. The table below shows the key fields of the common control frames as defined in IEEE 802.11-2020.

| Frame | Frame Control type/subtype | Main body content |
|---|---|---|
| RTS | Control, subtype 1011 | Duration and receiver address |
| CTS | Control, subtype 1100 | Duration and receiver address |
| ACK | Control, subtype 1101 | Receiver address |
| PS-Poll | Control, subtype 1010 | Association identifier and BSSID |
| BlockAck | Control, subtype 1001 | Starting sequence and bitmap |

Every frame ends with a four-byte Frame Check Sequence. The receiver address in an ACK is copied from the transmitter address of the frame being acknowledged. The duration in RTS and CTS is expressed in microseconds and covers the entire exchange including acknowledgements and interframe spaces.

Interframe spaces are the short waiting periods between transmissions. The Short Interframe Space (SIFS) is the smallest and is used for ACK, CTS, and other immediate replies. The Distributed Coordination Function Interframe Space (DIFS) is longer and is used before a new data frame. Because SIFS is shorter than DIFS, the receiver always wins the race to send an ACK, and no other station can insert a frame in the middle of an exchange. Understanding these gaps helps when reading timestamps in a capture: an ACK arriving one SIFS after a data frame is normal, while an ACK arriving later may be unrelated.

```mermaid
sequenceDiagram
    participant S as Station
    participant A as Access point
    participant O as Other station
    S->>A: RTS with duration
    A->>O: CTS with duration
    O->>O: Set network allocation vector
    S->>A: Data frame
    A->>S: ACK
```

The diagram shows the normal RTS/CTS exchange. The other station hears the CTS and defers, even though it may not have heard the RTS. This is exactly the hidden node case. After the data frame, the access point sends an ACK. The network allocation vector at the other station expires when the reserved duration ends.

## 6. Practical: observing control frames on Linux

The following workflow captures and counts control frames on your own lab network. It assumes a monitor-mode interface named wlan0mon, prepared as described in [[Airmon-ng]].

```bash
# Capture thirty seconds of traffic on the lab channel
sudo timeout 30 airodump-ng wlan0mon -c 11 -w ctrl_lab --write-interval 1
```

Use tshark to count control subtypes after the capture:

```bash
# Count control frame subtypes in the saved capture
tshark -r ctrl_lab-01.cap -Y 'wlan.fc.type == 1' -T fields -e wlan.fc.type_subtype | sort | uniq -c
```

Type 1 is the control frame type. A typical home capture will be dominated by ACK frames because every unicast data frame is acknowledged. If you see many RTS or CTS frames on a quiet network, look for a hidden node or an unusual device.

```bash
# Show ACK frames with their receiver address and signal strength
tshark -r ctrl_lab-01.cap -Y 'wlan.fc.type_subtype == 13' -T fields -e wlan.ra -e radiotap.dbm_ant_signal
```

Subtype 13 is an ACK. The field `radiotap.dbm_ant_signal` is available when the capture includes radiotap headers, as described in [[Packet-Capture-Wireless]]. Signal strength helps distinguish a legitimate access point from a nearby transmitter. If ACKs for your station appear from two very different signal strengths, investigate.

> [!tip]+ Correlate frames
>
> Match an ACK to the data frame that preceded it using the receiver address and a short time window. If an ACK appears without a matching data frame, that may be a forged frame or a retransmission you did not capture.

## 7. Security analysis: attack surface and mitigation

Control frames are forgeable because they are unauthenticated. The practical attacks are medium reservation abuse with CTS, false ACKs that suppress retransmission, and PS-Poll misuse. All require the ability to transmit on the channel, which means an injection-capable adapter in monitor mode. See [[Aireplay-ng]] for how transmission is performed and [[Driver-Compatibility]] for why some adapters cannot do it.

The impact of control-frame abuse is usually denial of service or privacy leakage rather than key recovery. That distinction is useful when prioritising defenses. An attacker who wants to read encrypted traffic must recover the key, which is a different problem covered in [[Handshake-Concepts]]. An attacker who only wants to disrupt service can use cheap control-frame forgery.

Detection is challenging because control frames are frequent and legitimate. A monitoring system should learn the normal rate of RTS, CTS, and ACK frames and alert on large deviations. It should also check for impossible durations, such as a CTS reserving the medium far longer than any single frame could need. These checks are developed in [[Wireless-Monitoring]].

Mitigation is limited. Management frame protection does not authenticate control frames. The best defenses are physical: keep the wireless signal inside your space, reduce transmit power, use modern equipment that implements clean channel access, and monitor the air. For an enterprise, wireless intrusion detection is the standard answer. The complete defense plan is in [[Wireless-Defense-Linux]].

## 8. Advanced: Block Acknowledgement and aggregation

Block Acknowledgement was introduced with 802.11n to support frame aggregation. Instead of acknowledging each frame, the receiver sends one BlockAck containing a bitmap. A bit set at position n means the frame with the corresponding sequence number arrived. This dramatically reduces overhead on fast links.

For an analyst, BlockAck changes what "reliable delivery" looks like. A capture may show many data frames followed by one BlockAck, with no individual ACKs. Counting individual ACKs will understate reliability in such a network. Wireshark decodes the bitmap and displays it clearly, so use that rather than counting ACK frames.

A sophisticated attack can manipulate the bitmap to claim frames were received when they were not. The sender then refuses to retransmit them, causing selective loss. This is a research-level technique and requires precise timing, but it reinforces the general rule: control frames are trusted by the protocol and are therefore a valid attack surface.

Automation of control-frame analysis is straightforward with tshark. A script can extract durations from RTS and CTS frames and flag values beyond a configured threshold. Always place such thresholds in a configuration file, document the rationale, and validate against a baseline capture from your own network so that legitimate traffic is not flagged.

## 9. A worked lab scenario

Consider a lab with one access point and two stations. You start a capture and notice that station A sends a frame, the access point replies with an ACK, and station B then sends a frame a moment later. This is normal medium sharing. Now imagine you inject a forged RTS from a third device with a long duration and observe that both stations stop transmitting for the reserved period. That behaviour is the network allocation vector at work, and it demonstrates how little trust the protocol places in control frames. In a lab you can repeat this experiment safely and record the frame timeline to confirm the cause.

A second scenario involves a hidden node. Place two stations so that each can see the access point but not each other, and send large files from both. Without RTS/CTS you will see retransmissions and low throughput. Enable RTS/CTS and the collisions should drop. This experiment explains why the mechanism exists and gives you a baseline of what legitimate RTS traffic looks like, which makes forged frames easier to spot. Both experiments must use equipment you own and low transmit power so the signals stay inside the lab.

## 10. Common mistakes

A common mistake is assuming every frame is acknowledged. Broadcast and multicast frames are not, so their apparent loss in a capture is normal.

Another mistake is treating RTS and CTS as security features. They manage the medium; they do not authenticate or encrypt anything. A forged CTS is still accepted.

A third mistake is confusing the association identifier in PS-Poll with a duration. Check the frame subtype before interpreting the Duration or ID field.

A fourth mistake is counting ACK frames to measure throughput. With aggregation and Block Acknowledgement, one control frame covers many data frames, so the count no longer tracks delivered packets. Use the higher-layer counters in Wireshark or tshark for throughput measurements instead.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aireplay-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aireplay-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
