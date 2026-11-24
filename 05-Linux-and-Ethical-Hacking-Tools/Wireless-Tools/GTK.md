---
title: GTK
aliases:
  - Group Temporal Key
  - WPA Group Key
tags:
  - wireless
  - security
  - keys
  - multicast
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GTK

> [!info]+ Key idea
>
> The Group Temporal Key protects broadcast and multicast traffic for all clients on a network. It is distributed in the four-way handshake and renewed whenever group membership changes.

## 1. Fundamentals: what the GTK is

The Group Temporal Key, shortened to GTK, is the key used to encrypt and authenticate broadcast and multicast frames on a protected wireless network. Unicast traffic between one client and the access point uses the Pairwise Transient Key, described in [[PTK]], but traffic sent to all clients or a group cannot use a per-client key. Instead the access point uses one shared group key that every associated client holds.

The GTK is delivered to each client during the four-way handshake, encrypted with the Key Encryption Key derived from that client's pairwise hierarchy, as described in [[Four-Way-Handshake]], so every client receives the same group key through a channel protected by its own unique pairwise key. It is then renewed by a separate group key handshake, so a capture shows both the four-way handshake and periodic two-frame group key exchanges. Understanding the GTK matters because it explains why a network with several clients still needs group key management, and why a departing client is a security concern.

The group key protects a limited set of traffic. Most user traffic is unicast and uses the pairwise key. Broadcast frames address all devices on the local network, such as ARP requests and some discovery protocols, and multicast frames address a group. These use the GTK. An observer who knows the GTK can read those frames, which can include information about devices on the network. See [[Data-Frames]] for the frame types.

> [!warning]+ Authorized lab only
>
> Analyse group keys only on an access point you own or in a prepared capture with dummy credentials. Never attempt to recover keys from a third-party network.

## 2. History and purpose

The need for a group key arises from the difference between unicast and broadcast delivery. In a wired network, a switch can send a frame to one port or flood it to many. In a wireless network, a broadcast frame is transmitted once and heard by every station in range. A single key is therefore needed for all of them, because the access point cannot encrypt the same frame differently for each client without sending it many times. The RSN framework defined in IEEE 802.11i introduced the group key hierarchy alongside the pairwise hierarchy to handle this case cleanly.

The design has an inherent tension. A group key is shared by every client, so any one client can decrypt group traffic. If a client leaves the network, it still knows the key until the key is changed. The protocol therefore changes the group key whenever membership changes, and periodically during long sessions. This is a practical compromise: broadcast efficiency is traded against the confidentiality of group traffic among current members.

For an auditor, the group key handshake is a useful marker in a capture. It indicates that a client joined or left, or that a periodic renewal occurred. Distinguishing it from the four-way handshake prevents a common analysis mistake, discussed in [[Capture-Analysis]].

## 3. Technical internals: delivery and renewal

The GTK is sent in handshake message 3 of the four-way exchange, encrypted with the KEK derived from the pairwise key hierarchy. Because it is encrypted with a key unique to the client, each client receives the same group key through a different protected channel. An observer who does not know the pairwise key cannot read the group key from this message. The group key is derived by the access point from the group master key and a random group nonce.

The group key handshake is a two-frame exchange. The access point sends a new group nonce and the encrypted GTK, and the client replies with an acknowledgement and integrity check. The group replay counter increases with each renewal. In a capture, the two frames are much shorter than the four-way handshake and carry an EAPOL key type that identifies them as group traffic. Wireshark labels them clearly, so use the label rather than guessing from frame size.

```mermaid
sequenceDiagram
    participant A as Access point
    participant C as Client
    A->>C: Pairwise handshake delivers GTK
    A->>C: Group handshake with new nonce
    C->>A: Group key acknowledgement
```

The diagram shows the relationship between the pairwise and group handshakes. The pairwise handshake establishes the client's session keys and delivers an initial GTK. A later group key handshake renews it without repeating the pairwise exchange. This is why a client can receive a new group key without re-authenticating.

### 3.1 Group replay counter

Each group key frame carries a replay counter. Receivers discard frames with an older counter, which prevents an attacker from replaying an old group key. If a client misses a renewal, it will reject subsequent frames until it receives the current key. This can cause connectivity problems that look like interference but are actually a key synchronization issue. Checking the counters in a capture helps diagnose the difference.

### 3.2 Group master key

The group master key is the root from which GTKs are derived. It is held by the access point and is refreshed at intervals. When a client leaves, the access point generates a new group master key and distributes a new GTK to remaining clients. This limits how long a former client can read group traffic. The group master key is not sent over the air, so an observer cannot derive future group keys from past captures.

## 4. Practical: observing the GTK in a lab capture

The group key itself is encrypted in transit and cannot be read from a capture without the pairwise key. What you can observe is the group key handshake and its timing. The following commands work on a capture from your own lab.

```bash
# List all EAPOL frames with their key type and replay counter
tshark -r hs_lab-01.cap -Y 'eapol' \
  -T fields -e frame.number -e frame.time_relative -e eapol.key.type -e wlan.eapol.key.replay_counter
```

The field `eapol.key.type` distinguishes pairwise from group key messages. Pairwise messages belong to the four-way handshake, while group messages belong to the group key handshake. Counting the two types separately gives a clear picture of the exchange sequence.

```bash
# Show group key handshake frames only
tshark -r hs_lab-01.cap -Y 'eapol.key.type == 1' \
  -T fields -e frame.number -e wlan.eapol.key.replay_counter -e wlan.eapol.key.key_info
```

The exact filter value depends on the dissector version, so confirm against the Wireshark field reference for the version you use. The output shows the replay counters, which should increase over time. A repeated counter suggests a retransmission or a crafted frame, as discussed in [[Capture-Analysis]].

> [!tip]+ Count handshake types separately
>
> When verifying a capture, count pairwise and group key frames separately. Four pairwise frames plus a pair of group frames is a common complete pattern. Mixing them into one count can make a good capture look broken.

## 5. Security analysis: shared key risks

Because the GTK is shared by all clients, a compromised client can read group traffic for the whole network. This is a structural limitation, not an implementation bug. It is one reason networks should use client isolation where possible, so that clients cannot communicate with each other directly even though they share a group key. Client isolation is a configuration option on many access points and is part of the defense plan in [[Wireless-Defense-Linux]].

When a client leaves the network, the group key should change, so that the departing device no longer has the key needed to decrypt future group frames. This is a membership control rather than a response to an attack, and it happens as part of normal access point operation. If it does not, the departing client can continue to decrypt multicast and broadcast frames it still receives. Most access points handle this automatically, but a misconfigured network may not. In a lab you can verify the behaviour by capturing before and after a client disconnects and checking whether a new group handshake occurs.

Replay protection limits an attacker's ability to reuse old group frames, but it cannot prevent a client that knows the current key from injecting valid group traffic. This is why network identity and client authentication matter. Enterprise networks use 802.1X and can revoke a client, described in [[802.1X-Linux]]. The impact of group key compromise is usually limited to local broadcast traffic, which can still include sensitive discovery information.

## 6. Advanced: group key management in enterprise networks

Enterprise networks often use more sophisticated group key management. A group key server may distribute keys to multiple access points, so that a client roaming between them does not need a new group key at each hop. This improves roaming performance and reduces the number of handshakes. It also creates a larger trust boundary, because the group key server holds material for many clients. Protecting that server is part of infrastructure security.

Multicast applications such as video streaming can make group traffic a large fraction of total traffic. In such networks the group key changes less frequently to avoid disruption, which increases the window during which a former member could read traffic if revocation is slow. This is a design trade-off between performance and confidentiality. An auditor should document the renewal interval as a finding when multicast is heavily used.

For analysis, a script can count group key handshakes over time and report the renewal interval. This is useful for verifying that a network changes its group key on membership changes. Validate the EAPOL type field before counting, because different dissector versions expose it differently. Keep the script simple and state which field version it assumes. This is a small but useful piece of automation for a monitoring workflow, described in [[Wireless-Monitoring]].

## 7. The group key threat model

The group key has a different threat model from the pairwise key. A pairwise key is known to exactly two parties, so a compromise is isolated to one client. A group key is known to every client, so the trust boundary includes the whole set of current members. This is why client isolation is such an important control on networks where clients do not need to talk to each other. With isolation enabled, even a client that knows the group key can only send frames toward the access point and cannot reach other clients directly.

The threat is most relevant on networks with many users, such as cafes, campuses, and guest networks. A malicious client can read broadcast frames that other clients emit, which may include discovery traffic revealing device names or services. Multicast applications can carry more substantial data. The mitigation is not to abandon group keys, because broadcast delivery requires them, but to limit what is sent at layer two and to isolate clients. Application-layer encryption protects the content even if group traffic is observed.

Rekeying limits the duration of exposure. When a client leaves, a new group key excludes it from future group traffic. The speed of this process depends on the access point implementation. In a lab you can verify that a group key handshake follows a client disconnect by capturing the timeline and correlating the disassociation frame with the EAPOL group message. If no renewal occurs, that is a configuration finding worth reporting. The procedure is described in [[Wireless-Monitoring]].

For an auditor, the report should state which traffic uses the group key, how often it is renewed, and whether client isolation is enabled. These are concrete, verifiable facts that describe the real risk. Avoid vague claims about encryption being broken; the group key design is sound, but its shared nature has predictable consequences that must be managed.

## 8. Worked lab scenario

Configure your lab access point with WPA2 and connect two clients. Capture the exchange from a monitor-mode interface. Identify the four-way handshake for each client and the group key handshake that follows each association. Record the replay counters and confirm they increase. Then disconnect one client and observe whether a new group key handshake occurs for the remaining client. This demonstrates membership-based rekeying. Next, send a broadcast frame from one client and confirm in the capture that it is protected, which you can see from the Protected Frame bit described in [[Data-Frames]]. Record only the values your hardware reports and never invent output. All activity must stay on your own isolated network with dummy credentials.

## 9. Group keys in modern standards

Newer standards introduce group key management enhancements for efficiency and security. In networks with many access points, a group key server can distribute keys so that roaming clients do not require a fresh handshake at every hop. This improves latency for real-time traffic. It also means that the group key material exists on more devices, which raises the importance of securing the infrastructure. An attacker who compromises the key server could affect many clients at once, which is a very different risk from compromising a single access point.

Multicast traffic itself is also evolving. Standards such as 802.11aa define improvements for audio and video streaming, and these can increase the proportion of traffic protected by the group key. In such networks the renewal interval becomes a more significant security parameter, because a long interval means a departing client retains group access longer. An auditor should record the interval and the client removal process as part of the assessment, rather than only checking that a group key exists.

For the lab, these advanced topics are optional. The essential learning outcome is that group traffic uses a shared key with a distinct handshake and renewal process. Once that is understood, the advanced material follows naturally. Keep the lab simple and verify each concept with an observation from a capture before moving to the next. This approach avoids the common mistake of memorising handshake names without understanding what they accomplish.

## 10. Common mistakes

A common mistake is counting group key frames as part of the four-way handshake. They are a separate two-frame exchange.

Another mistake is assuming the GTK protects all traffic. It protects broadcast and multicast; unicast uses the PTK.

A third mistake is treating a group key change as evidence of an attack. It is normal when a client joins or leaves, so correlate it with association frames before drawing conclusions.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
