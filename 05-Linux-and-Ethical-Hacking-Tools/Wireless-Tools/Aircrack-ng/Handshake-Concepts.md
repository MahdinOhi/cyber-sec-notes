---
title: Handshake Concepts
aliases:
  - Capturing a Handshake
  - Handshake versus Password
tags:
  - wireless
  - aircrack-ng
  - handshake
  - keys
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Handshake Concepts

> [!info]+ Key idea
>
> A captured four-way handshake is not a password. It is a set of integrity values that lets an offline tool test guesses, so capture and recovery are two different steps with different implications.

## 1. Fundamentals: what a handshake is

A handshake in this context is the four-way exchange that establishes session keys between a client and an access point, described in [[Four-Way-Handshake]], and it is the event that the entire Aircrack-ng capture workflow is built around. It occurs immediately after association and before encrypted data flows. The four EAPOL frames carry nonces, key identifiers, and integrity checks, but they never carry the password or the pairwise master key, which is the central fact this note explains. Understanding what the frames contain is the first step to understanding what can and cannot be done with a capture.

When the Aircrack-ng workflow says it "captures a handshake," it means a monitor-mode adapter recorded those four frames into a pcap file, as described in [[Packet-Capture-Wireless]]. This is passive and nearly undetectable, because the observing adapter sends nothing during the recording. When the workflow says it "recovers a password," it means an offline tool tested candidate passwords against the recorded integrity values, as described in [[Aircrack-ng-Tool]]. The two statements should never be conflated.

> [!warning]+ Authorized lab only
>
> Capture handshakes and test passwords only against an access point you own or a prepared capture with dummy credentials. Never apply this workflow to a third-party network.

## 2. What the four frames contain

Message 1 carries the access point's nonce, ANonce. Message 2 carries the client's nonce, SNonce, and an integrity check computed with the key confirmation key. Message 3 carries the group key and another integrity check. Message 4 is the client's final confirmation. The nonces and addresses are sent in the clear, and the integrity checks are derived from the pairwise master key, as described in [[PTK]] and [[PMK]].

The important observation is that the integrity check acts as a verifier, a value that proves a computation was done correctly but does not reveal the secret used to do it. An observer who knows the password and the SSID can derive the PMK, combine it with the captured nonces and addresses to derive the PTK, and recompute the integrity check. If the recomputed value matches the recorded one, the password guess was correct. This is the entire basis of the offline test, as described in [[Wordlist-Based-Auditing]]. The password itself is never transmitted and never appears in the capture, which is why an observer must resort to guessing rather than reading.

The fact that the verifier exists is a design consequence of proving possession of a shared key. WPA3-SAE changed the exchange so that this verifier is not exposed offline, as described in [[SAE]] and [[WPA3-Limitations]]. Understanding this difference explains why the workflow changes between generations.

## 3. The capture process

To capture a handshake on an owned access point, prepare a monitor-mode interface as described in [[Airmon-ng]], identify the access point's BSSID and channel with airodump-ng as described in [[Airodump-ng]], and lock the capture to that channel as described in [[Wireless-Channel-Selection]]. A client must associate during the capture. If none does, a small controlled deauthentication against your own client forces a reconnect, as described in [[Deauthentication-Linux]].

```bash
# Capture on the lab channel and BSSID
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w hs_lab --write-interval 1

# Verify that EAPOL frames were recorded
tshark -r hs_lab-01.cap -Y 'eapol' -T fields -e frame.number -e frame.time_relative -e eapol.type
```

The sample values in the commands must be replaced with your own lab values before they are run. Verification with tshark is essential because the capture tool's own status indicator can be optimistic in what it reports, as described in [[Capture-Quality]]. A capture with fewer than four EAPOL frames is incomplete for teaching purposes, even if a tool marks it as captured by its own indicator. Record the actual output rather than inventing it.

### 3.1 Why all four frames matter

Different tools require different subsets of the exchange, but a teaching lab should aim for all four. Message 2 and message 3 carry the essential nonces and integrity checks, while messages 1 and 4 confirm the sequence and allow a reader to reconstruct the exchange. A complete capture makes the analysis explainable frame by frame, which is the goal of this series. See [[Capture-Analysis]].

### 3.2 Multiple handshakes

A long capture may include several handshakes for the same client, caused by roaming, rekeying, or repeated reconnects, as described in [[PMK]]. Each has different nonces and must be treated as a separate session during analysis. Grouping frames by association prevents mixing values from different sessions, which would produce incorrect offline results, as described in [[BSSID-and-Client-Analysis]].

## 4. The recovery process

Recovery is entirely offline and can be performed on a machine that has no wireless hardware and no network connection. The analyst runs aircrack-ng with a wordlist, as described in [[Aircrack-ng-Tool]]. For each candidate password the tool derives a PMK from the password and SSID, derives the PTK from the captured nonces and addresses, and checks the integrity value. A match identifies the password. No frames are sent, and the access point is never contacted at any point in the process.

The outcome depends on the password and the wordlist used, not on the strength of the cipher. A long random password will not be recovered with a small wordlist, while a short dictionary password will be. This is why the wordlist must be one you created yourself with dummy values, as described in [[Wordlist-Based-Auditing]], and never a downloaded database of real passwords. A failure says only that the tested guesses did not match, not that the network is secure against every possible attack.

```mermaid
flowchart TD
    CAP["Capture four EAPOL frames"] --> VERIFY["Verify completeness"]
    VERIFY --> GUESS["Test candidate passwords offline"]
    GUESS --> CHECK["Compare integrity value"]
    CHECK --> RESULT["Password found or not found"]
```

The diagram makes the separation clear. Capture and verification happen before the offline test, and recovery is a separate stage. A report should state which stages were reached.

## 5. Capturing versus recovering in a report

These are distinct claims with distinct evidence. Capturing a handshake is evidenced by a capture file containing four EAPOL frames, which anyone within range of a client association could have recorded. Verifying completeness is evidenced by a tshark summary. Recovering a password is evidenced by an offline tool result with a documented wordlist. A report that says "the WiFi was cracked" without distinguishing these steps is imprecise and overstates the finding, which is why the vault requires precise language in every report.

The implications for the owner of the network also differ substantially, which is why the two must never be reported as the same event. A captured handshake does not by itself compromise the network, because the attacker still needs the password. A recovered password does compromise a WPA2-Personal network, because the attacker can then associate as a legitimate client, as described in [[WPA2-Security]]. The remediation follows from the finding: if only a handshake was captured, key strength is the control; if a password was recovered, it must be changed and the reason investigated. See [[Wireless-Defense-Linux]].

Detection differs too. The capture step is passive and undetectable by the network being observed. A forced reconnect used to trigger it can be detected through deauthentication monitoring, as described in [[Wireless-Monitoring]]. The offline test leaves no trace in the victim network at all. A report should state these detection limits honestly.

## 6. Security analysis

The security lesson is that the strength of a WPA2-Personal network rests on the password, not on the apparent complexity of the handshake. An observer does not need to attack AES, because the handshake gives them a way to test guesses offline, as described in [[WPA2-Linux]]. This is why a long random key is an effective mitigation and why WPA3-SAE was designed to remove the offline verifier, as described in [[SAE]].

For an owned lab, demonstrate both outcomes. Capture a handshake and test a small dummy wordlist that contains the password, then repeat with a password that is not in the list. Compare the results and record them. This pair makes the distinction concrete and provides evidence for the report. Keep all credentials as dummy values and use only equipment you own.

A capture contains identifiers for nearby devices as well as the handshake verifier, so handle every capture as sensitive data. Restrict permissions and define a retention period, as described in [[Packet-Capture-Wireless]]. This is part of professional evidence handling.

## 7. Advanced: why the verifier exists

The integrity check in the handshake serves a legitimate purpose: it lets the client and access point confirm that both know the master key without sending it. Any protocol that proves knowledge of a secret with a message must produce something a party who knows the secret can compute. In a pre-shared key system, an observer who knows the password can do the same computation, which is why the offline test exists. The problem is not a mistake in the four-way handshake; it is that the master key is a guessable password.

SAE addresses this by making each guess require an interaction with the other party, as described in [[SAE]]. Enterprise authentication addresses it by deriving the master key from a strong authentication exchange rather than a shared password, as described in [[802.1X-Linux]]. Both changes attack the root cause rather than the handshake itself. Understanding this explains why the four-way handshake is still used in WPA3.

For automation, a script can count EAPOL frames and extract nonces from a capture, then verify that the sequence matches the expected four messages before any offline test is attempted. Validate frame fields and treat parsed values as untrusted. Such a guard is a useful teaching tool because it forces the learner to confirm capture quality before drawing conclusions. Label it as educational and keep it in the lab.

## 8. A worked comparison lab

The learner configures an owned access point with WPA2-Personal and a short dummy password, then connects one client and captures the association with airodump-ng. Verification with tshark confirms four EAPOL frames. A small wordlist containing the dummy password and a few wrong guesses is created, and aircrack-ng identifies the correct value. This establishes the positive case: a complete handshake plus a guessable password yields recovery.

The learner then changes the access point's password to a long random dummy value, captures a new handshake, and repeats with the same wordlist. The test fails. The capture is still complete, which proves that capture success and recovery success are independent. The learner records both results side by side in a table with the configuration, capture file, and wordlist for each case. This table is the clearest possible evidence for the central distinction of this note.

Finally, the learner configures WPA3-SAE with a dummy password, captures an association, and attempts the same offline workflow. It does not yield a password, illustrating the protocol change described in [[WPA3-Limitations]]. The lab ends by restoring the secure WPA3 configuration, verifying the RSN element from a beacon, and confirming the client is associated with the expected BSSID. Every value comes from observation, and no output is invented.

## 9. Common failure scenarios

A capture may contain beacons and data frames but no EAPOL frames at all because no client associated during the capture. In a lab the fix is to connect a client or use a small controlled deauthentication against your own client, as described in [[Deauthentication-Linux]]. This is a capture problem, not a password problem, and running the offline tool will not help.

A capture may contain EAPOL frames from a group key handshake rather than the four-way handshake, as described in [[GTK]]. An analyst who counts EAPOL frames without distinguishing types may believe a handshake is present when it is not. Use the key information flags in tshark to identify the message types, as described in [[Capture-Analysis]].

A capture may include two handshakes from different associations, and mixing their nonces produces incorrect results. Group frames by association using authentication and association frames as boundaries, as described in [[BSSID-and-Client-Analysis]] above. A careful analyst treats the capture as a timeline rather than a bag of frames.

## 10. The role of the SSID and enterprise mode

The SSID is an input to the PMK derivation in Personal mode, which is why two networks with the same password but different names produce different keys, as described in [[PMK]]. An analyst who records the wrong SSID from a capture will derive a wrong PMK even with the correct password, so confirming the name from beacons before testing is essential. A hidden SSID does not help the network, because the name appears in probes and is needed by legitimate clients, as described in [[SSID]].

In enterprise mode the master key does not come from a password and SSID but from an 802.1X authentication exchange, as described in [[802.1X-Linux]]. The four-way handshake still runs, so EAPOL frames still appear in a capture, but there is no shared password to test offline. An auditor who sees a handshake and assumes a wordlist attack will work has misunderstood the architecture. The correct assessment focuses on the EAP method and certificate validation, as described in [[Wireless-Authentication-Linux]].

This distinction explains why the workflow in this series always begins by reading the RSN element from a beacon. It tells you the authentication suite and cipher, which determine whether the offline test is even applicable, as described in [[Wireless-Encryption-Linux]]. A careful analyst chooses the workflow after understanding the network, not before.

## 11. Common mistakes

A common mistake is saying a captured handshake contains the password. It does not; it contains a verifier for testing guesses.

Another mistake is treating a failed wordlist test as proof the network is secure. It proves only that the guesses did not match.

A third mistake is applying the WPA2 workflow to a WPA3-SAE capture. The offline verifier is not present, so the method does not apply and any claimed result would be false.

A fourth mistake is counting EAPOL frames without checking their types. Group key frames also use EAPOL, so the count must distinguish the four-way handshake from the group handshake.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED WPA3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
