---
title: Aircrack-ng Tool
aliases:
  - aircrack-ng command
  - Offline Key Recovery Tool
tags:
  - wireless
  - aircrack-ng
  - offline
  - tool
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Aircrack-ng Tool

> [!info]+ Key idea
>
> The aircrack-ng command tests captured WPA2 handshakes against a wordlist offline. It never contacts the network and never recovers a key by breaking AES; it only finds weak passwords.

## 1. Introduction and purpose

The aircrack-ng command is the offline analysis tool of the suite and the only component that does not need a live wireless interface to do its job. It reads a capture file, locates a four-way handshake, and tests candidate passwords against it, as described in [[Aircrack-ng-Architecture]] and [[Wordlist-Based-Auditing]]. It does not need a wireless adapter, does not transmit, and can be run on a separate machine. Its result depends entirely on whether the password appears in the wordlist, not on the strength of the cipher.

Understanding this tool requires understanding the distinction between capturing a handshake and recovering a password, developed in [[Handshake-Concepts]]. The capture contains integrity values derived from the password, not the password itself. The offline tool guesses passwords, derives keys from each guess, and checks the integrity value. A match means the guess was correct. A strong password will not be recovered by this method in reasonable time, even though the capture itself remains perfectly valid.

> [!warning]+ Authorized lab only
>
> Use this tool only with captures from an access point you own or prepared captures with dummy credentials. Use only wordlists you created for the lab. Never use leaked password databases or real credentials.

## 2. History and project status

The original aircrack tool recovered WEP keys from large captures of data frames, exploiting the weaknesses described in [[WEP-Linux]]. With WPA and WPA2, the tool's role changed to testing captured handshakes against wordlists. It remains the best-known component of the suite and is actively maintained; this note assumes Aircrack-ng 1.7.x. The exact options and displayed fields should be confirmed with `--help` for your installed version, because they have changed over releases.

The tool's reputation is sometimes misunderstood. It does not "crack WiFi" in a general sense. It finds a password when that password is guessable from a list. The distinction matters for reporting: a failed test means the password was not in the list, not that the network is secure against every attack. See [[WPA2-Security]] for the accurate scope of what a strong configuration prevents.

## 3. Syntax and important options

The basic invocation takes a capture file and a wordlist.

```bash
# Test a capture with a lab wordlist
aircrack-ng lab_capture-01.cap -w /path/to/lab_wordlist.txt

# Select a specific network by ESSID when several are present
aircrack-ng lab_capture-01.cap -w lab_wordlist.txt -e LabAP

# Show help and version information
aircrack-ng --help
```

The positional argument is the capture file written by airodump-ng, as described in [[Airodump-ng]], which must be a file the learner created in the lab. The `-w` option supplies a wordlist file, one candidate password per line. The `-e` option selects a network by its ESSID when a capture contains several, which is useful if neighbouring networks were recorded. A capture should be filtered by BSSID before testing to avoid ambiguity, as described in [[BSSID-and-Client-Analysis]], because several networks may be present in one file.

No elevated privileges are needed for offline analysis, which makes it easy to move the work to a dedicated machine. This is a useful security property: the capture can be moved to an isolated analysis machine that has no wireless adapter and no network access. In a lab this reduces the chance of accidental interaction with a live network.

### 3.1 Option summary

| Option | Purpose |
|---|---|
| `-w FILE` | Wordlist file of candidate passwords |
| `-e ESSID` | Select a network name in the capture |
| `-b BSSID` | Select a network by access point address |
| `-a MODE` | Force a protocol mode in some versions |

Exact options vary by version; confirm with the official documentation and the help output. Never use a downloaded password database, even for a lab. Create a small wordlist containing the dummy password and a few wrong guesses, as described in [[Wordlist-Based-Auditing]].

## 4. Internal working

Aircrack-ng reads the capture file and searches for the EAPOL frames of a four-way handshake, as described in [[Four-Way-Handshake]]. It identifies the access point and client addresses, the SSID, the ANonce and SNonce, and the message integrity check that together make the offline comparison possible. For each candidate password, it derives a PMK from the password and SSID, derives a PTK from the nonces and addresses, and computes the integrity check with the KCK, as described in [[PMK]] and [[PTK]]. A value matching the recorded one indicates a correct guess.

```mermaid
flowchart TD
    CAP["Read capture file"] --> HS["Extract handshake values"]
    HS --> GUESS["Derive candidate from password and SSID"]
    GUESS --> PTK["Derive PTK from nonces and addresses"]
    PTK --> MIC["Compare integrity value"]
    MIC --> MATCH{"Match"}
    MATCH -->|Yes| FOUND["Password identified"]
    MATCH -->|No| NEXT["Try next candidate"]
    NEXT --> GUESS
```

The diagram shows why the process is offline and repeatable. Nothing depends on the network after the capture, so guesses can be tested as fast as the machine allows. The cost of the password derivation, described in [[PMK]], makes each guess deliberately expensive, which is why the length and randomness of the key matter.

The tool cannot recover a password from a capture that lacks a complete handshake, as described in [[Capture-Quality]], because the integrity value needed for comparison is absent. It also cannot apply this method to WPA3-SAE, because SAE does not expose an offline verifier, as described in [[WPA3-Limitations]]. An auditor must confirm the protocol from the RSN element before choosing the workflow, as described in [[WPA2-Linux]].

### 4.1 Illustrative process, not invented output

This note does not reproduce tool output because exact text depends on the version, the hardware, and the environment in which the capture was made. In a lab, run the command with a small wordlist and record the actual result. Label any example output as illustrative and never present fabricated output as evidence. This standard is required by the style guide and by the vault's research rules.

## 5. Practical: a complete offline test

The following sequence assumes a capture from an owned access point and a wordlist you created. It does not require a wireless interface.

```bash
# Verify the capture contains EAPOL frames before testing
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e eapol.type | sort | uniq -c

# Create a small dummy wordlist for the lab
printf 'WrongGuessOne\nWrongGuessTwo\nLabOnlyDummyPass\n' > lab_wordlist.txt

# Run the offline test
aircrack-ng lab_capture-01.cap -w lab_wordlist.txt -e LabAP
```

Replace the sample name and values with your own. The first command is a guard: if no EAPOL frames are present, the offline test cannot succeed, as described in [[Handshake-Concepts]]. The second command creates a wordlist with a dummy password, which is the only kind permitted in this series. The third runs the test. Record the result you see rather than inventing one.

To demonstrate that the tool tests passwords rather than breaking encryption, repeat the test with a long random dummy password that is not in the wordlist. The test should fail. This pair of results is strong evidence for the claim that password quality decides the outcome, as described in [[Wordlist-Based-Auditing]].

> [!tip]+ Verify before testing
>
> Always confirm a complete handshake with tshark before running aircrack-ng. A failed test on an incomplete capture is misleading and wastes time.

## 6. Security analysis

The tool's capability is narrow. It finds a weak pre-shared key from a captured handshake. It does not break CCMP, does not apply to enterprise authentication where there is no shared key, as described in [[802.1X-Linux]], and does not apply in the same way to WPA3-SAE, as described in [[WPA3-Limitations]]. A report must state these limits rather than implying that the tool defeats WiFi security generally.

Detection of the offline process is impossible from the victim side because it happens entirely on the analyst's machine. The only observable stage is the capture, which is passive, and any active step used to trigger a reconnect, such as deauthentication, as described in [[Deauthentication-Linux]]. Defense therefore focuses on strong keys and modern protocols, as described in [[Wireless-Defense-Linux]].

Handling captures securely matters because a file may contain a verifier for the network password as well as identifiers for every device that was in range. A capture contains identifiers and a verifier for the network password, so it should be stored with restricted permissions and a defined retention period. In a lab, use dummy credentials so that a leaked capture has no real value. This is part of evidence handling, described in [[Capture-Analysis]].

## 7. Advanced: performance and limits

Offline testing speed depends on the CPU, the implementation, and the deliberate cost of the PBKDF2 derivation described in [[PMK]], which is designed to make each guess expensive. A longer wordlist takes proportionally longer, and a GPU-based tool in the password domain can be faster for a prepared hash format, but that is a different toolchain outside this suite. In a lab, use a small wordlist so the exercise completes quickly and the lesson stays focused.

A capture may contain several handshakes from one network, for example when a client reconnects several times during the capture. The tool can use different handshakes to verify candidates, and a capture with more than one improves reliability, as described in [[Capture-Quality]]. When analysing a long capture, group EAPOL frames by association before testing, as described in [[Capture-Analysis]]. Mixing handshakes from different sessions produces incorrect results.

For automation, a script can verify the handshake with tshark, run aircrack-ng with a controlled wordlist, and capture the result for a report in a reproducible way. Each stage should check its exit status and log its output. Treat tool output as untrusted data and validate it before storing. Label educational scripts as such and use them only with lab captures.

## 8. A worked offline audit exercise

The learner begins with a capture from the owned lab access point, created with airodump-ng as described in [[Airodump-ng]] and stored in a dedicated evidence directory. Before running the offline tool, the learner verifies with tshark that four EAPOL frames are present and records the SSID and BSSID from the beacons. This confirmation establishes that the file is usable. The learner then creates a wordlist containing three wrong dummy guesses and the correct dummy password for the lab, and runs aircrack-ng against the capture with the ESSID filter. A successful result should identify the dummy password, and the learner records the exact command and output observed.

The learner then repeats the test with a wordlist that contains only wrong guesses. The result should be a failure, which demonstrates that the tool reports only what the wordlist contains. This negative result is as educational as the positive one and should be recorded with equal care. The learner then changes the access point's password to a long random dummy value, captures a new handshake, and repeats the test with the original wordlist. The failure shows that key strength defeats this workflow without changing the encryption protocol.

Finally, the learner switches the access point to WPA3-SAE with a dummy password, captures a new association, and attempts the same offline workflow. It should not yield a recoverable password, illustrating the protocol difference described in [[WPA3-Limitations]]. The lab ends with a summary table of configuration, capture file, wordlist, and result for each case. Every value comes from observation, nothing is invented, and all credentials are dummy values.

## 9. Capturing versus recovering in the report

A professional report distinguishes three claims. First, a handshake was captured, which is a passive observation that anyone in range could make. Second, the capture was verified as complete by finding four EAPOL frames. Third, a password was recovered by testing a wordlist offline. These are different statements with different implications, and conflating them overstates the finding. The report should state which of the three was reached and provide evidence for each, as described in [[Handshake-Concepts]].

If the offline test failed, the report should say that the password was not found in the wordlist used, not that the network is secure. A wordlist is always incomplete, so a failure only bounds what was tested. A useful report records the wordlist source, size, and construction, all within the lab, so a reader understands the limits. This honesty is a core standard of the vault and aligns with the research rules in AGENTS.md.

The remediation section should follow from the finding. If a dummy password was recovered quickly, the recommendation is a long random key or a move to WPA3-SAE, as described in [[Wireless-Defense-Linux]]. If the network is enterprise-authenticated, the recommendation shifts to configuration review because there is no shared key to test, as described in [[802.1X-Linux]]. Matching the recommendation to the actual architecture is what makes the report useful.

## 10. Alternatives and integration

For deeper inspection of the same capture, Wireshark and tshark provide field-level views that the aircrack-ng command does not, as described in [[Capture-Analysis]]. A report is stronger when it includes both the tool result and a tshark summary of the EAPOL frames, because a reader can verify that the input was valid. For faster offline testing with GPU acceleration, tools in the password domain can be used when the correct hash format is prepared, but that is a separate toolchain documented elsewhere in the vault. The right tool depends on the question: capture quality is a Wireshark question, while password testing is an aircrack-ng question.

The suite also includes airdecap-ng, which decrypts captured traffic when a key is known. After an authorized recovery in the lab, the learner can use the recovered dummy key to decrypt the same capture and read the traffic, which demonstrates the consequence of a weak password. This must be done only with dummy data from the owned lab. It is a powerful teaching step because it connects an abstract key recovery to readable traffic.

Integration with reporting templates is straightforward. The report should record the capture file name, the handshake verification, the wordlist construction, the tool version, and the result, as described in [[Wordlist-Based-Auditing]]. These values make the exercise reproducible and keep the report honest about what was and was not tested. This matches the evidence standards across the vault.

## 11. Common mistakes

A common mistake is running the tool against a capture without EAPOL frames. It cannot recover anything from such a file.

Another mistake is using a wordlist from an untrusted source. Use only a list you created with dummy values.

A third mistake is claiming that a successful test means the cipher was broken. It means only that the password was in the list, which is a very different claim.

A fourth mistake is treating a failed test as proof of security. It proves only that the tested wordlist did not contain the password.

## References

- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED WPA3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
