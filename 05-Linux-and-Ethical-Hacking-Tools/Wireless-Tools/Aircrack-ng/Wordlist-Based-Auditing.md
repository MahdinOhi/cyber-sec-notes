---
title: Wordlist-Based Auditing
aliases:
  - Wireless Wordlist Attack
  - WPA PSK Dictionary Audit
tags:
  - wireless
  - aircrack-ng
  - passwords
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wordlist-Based Auditing

> [!info]+ Key idea
>
> Wordlist-based auditing tests whether a captured WPA2 handshake can be opened with a password from a candidate list. The attack is offline: once the handshake is captured, no further packets are sent to the access point. Its success depends entirely on the password being present in the list.

## 1. Fundamentals: what the test actually does

A WPA2-Personal network derives its encryption keys from the pre-shared key (PSK), the network SSID, and the nonces exchanged in the four-way handshake described in [[Handshake-Concepts]]. An attacker who records that handshake can guess a candidate password, derive the same keys locally, and check whether the derived key verifies against the handshake's message integrity code. If it does, the candidate is the network password.

This is an offline dictionary attack. It is fundamentally different from online guessing, where each attempt must be sent to the network and can be detected and rate-limited. Offline attacks are limited only by the tester's computing power and the quality of the wordlist.

> [!warning]+ Authorized lab only
>
> Run this workflow only against an access point you own or an isolated wireless lab, using a password you generated for the exercise. Never test a neighbour's network. A captured handshake contains data derived from a real network password and must be handled as sensitive evidence.

## 2. The candidate space

The search space is not the full password space but the list supplied to the tool. Effective lists for a lab exercise include:

- common passwords and leaked-password lists, used only as generated test data;
- words from the target organisation's public website, for authorized engagements;
- patterns such as `Company2026`, `labpassword1`, or a known SSID plus a year;
- rule-derived variants that append digits or substitute characters, as in [[WPA2-Security]].

The critical insight is that WPA2-Personal security is only as strong as the passphrase. A long random passphrase of 20 or more characters from a large alphabet defeats wordlist attacks in practice, while a short or dictionary-based password falls quickly.

## 3. Command-line workflow

The tool used for key derivation testing is `aircrack-ng`, introduced in [[Aircrack-ng-Tool]]. The basic invocation reads a capture and a wordlist:

```bash
# Test a captured handshake against a wordlist
aircrack-ng -w /usr/share/wordlists/rockyou.txt -b 00:11:22:33:44:55 lab_capture-01.cap
```

Options:

- `-w` specifies the wordlist file, one candidate per line.
- `-b` selects the target BSSID (Basic Service Set Identifier, the MAC address of the access point) when the capture contains multiple networks.
- The final argument is the capture file produced by [[Airodump-ng]] and described in [[Packet-Capture-Wireless]].

Expected output begins with a summary of the capture, lists the access points found, and then tests candidates. A successful result prints `KEY FOUND!` followed by the passphrase in ASCII and hexadecimal. A failure after the whole list is exhausted reports that no key was found. All output shown in this series is illustrative and depends on the installed version.

A more controlled test with a tiny generated list:

```bash
# Create a five-candidate lab wordlist
printf 'wrongone\nlabpass2026\nlabpassword\nqwerty123\ncorrect-lab-pass\n' > lab_words.txt

# Run the audit
aircrack-ng -w lab_words.txt -b 00:11:22:33:44:55 lab_capture-01.cap
```

This is the recommended first exercise: the result is predictable, the runtime is short, and every candidate can be explained.

## 4. Verifying the input capture

Before interpreting a result, verify that the capture actually contains a usable handshake. [[Capture-Quality]] explains the checks in detail, and [[Capture-Analysis]] demonstrates tshark queries. A quick command-line check:

```bash
# Count EAPOL key frames in the capture
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number | wc -l
```

A count of four or more is a promising sign, but the frames must be a complete exchange for the same BSSID and client, not four unrelated retransmissions. Use the field-level analysis in [[Capture-Analysis]] to confirm.

If the handshake is incomplete, return to [[Airodump-ng]] and recapture. A negative result from an incomplete handshake proves nothing about the password.

## 5. Performance and parallelism

Offline WPA2 testing is computationally expensive because each candidate requires an PBKDF2-HMAC-SHA1 derivation followed by the four-way handshake verification. Aircrack-ng uses the CPU by default and can use GPU acceleration when built with compatible OpenCL support. Performance depends on:

- CPU core count and clock speed;
- GPU availability and driver quality;
- the number of access points in the capture, because each is tested;
- wordlist size and candidate length.

Practical guidance for a lab: start with a small list, measure elapsed time, and only then scale up. Use the `-a` option to restrict the attack to WPA or WEP mode when the capture is ambiguous, and `-b` to reduce the number of targets. Avoid running the test on a machine needed for other work, because the process will consume available compute.

## 6. Interpreting results

Three outcomes are possible:

1. **The key is found.** Record the passphrase, the BSSID, the capture file name, and the time. Explain in the report that the password appeared in the tested list, not that the WPA2 algorithm was broken.
2. **The list is exhausted with no key.** This means only that this particular list did not contain the password. It is not evidence that the network is secure.
3. **The tool reports no handshake.** This is a capture problem, addressed in [[Troubleshooting-Aircrack]] and [[Capture-Quality]].

A common analytical error is treating a failed wordlist audit as proof of strong security. The correct conclusion is narrowly scoped: the tested candidates did not match.

## 7. Security analysis

For defenders, this exercise demonstrates why passphrase policy matters. WPA2-Personal does not rate-limit offline guessing; an attacker who captures one handshake can test billions of candidates without touching the network. Defensive measures include:

- using long random passphrases with at least 20 characters from a broad alphabet;
- rotating the PSK when staff leave;
- moving to WPA3-Personal, where SAE described in [[WPA3-Limitations]] resists offline dictionary attacks;
- using WPA2-Enterprise with 802.1X and RADIUS for organisations, as described in `03-Network-Security/Wireless-Security/`;
- monitoring for deauthentication floods that force clients to re-associate and produce fresh handshakes, as described in [[Deauthentication-Linux]].

Detection of the offline phase is impossible from the network. The only observable part is the capture, which may involve a client being deauthenticated or an unusual amount of probe traffic. Defenders therefore focus on preventing handshake capture from being useful, not on detecting the password test itself.

## 8. Troubleshooting

| Symptom | Likely cause | Correction |
|---|---|---|
| `No valid WPA handshakes found` | Incomplete or corrupted four-way exchange | Recapture with [[Airodump-ng]] and verify with [[Capture-Analysis]] |
| Wrong BSSID tested | Multiple networks in capture | Supply `-b` with the lab access point's MAC |
| Wordlist file not found | Wrong path or permissions | Use an absolute path and verify with `ls -l` |
| Extremely slow progress | Large list, CPU-only build | Reduce scope with `-b`, use a smaller list, confirm OpenCL support |
| Key found but authentication fails | Typo in transcription or wrong SSID | Re-check SSID spelling and retype the key |

## 9. Advanced topics

Rule-based augmentation expands a small list into many variants by appending numbers, changing case, or substituting characters. Aircrack-ng itself does not apply the same rule engine as Hashcat, so many practitioners generate an expanded list externally and feed it with `-w`. The password-audit principles in `05-Linux-and-Ethical-Hacking-Tools/Password-and-Credential-Tools/Password-Authentication.md` apply directly: entropy determines resistance, and rule expansion only explores a narrow structured subspace.

For WPA3 networks this workflow does not apply, because SAE prevents the offline verifier that WPA2 exposes. The correct defensive conclusion is that protocol choice matters more than passphrase complexity in modern deployments.

## 10. Summary

Wordlist-based auditing tests captured WPA2 handshakes against candidate passwords offline. It requires a complete handshake, a correct BSSID, and a candidate list. A successful result shows that the password was guessable from that list; a failed result proves only that the list was insufficient. Defenders should use long random passphrases, WPA3 where possible, and enterprise authentication for organisations.

## Knowledge check

1. Why is this attack called offline?
2. What does a `KEY FOUND!` result actually prove?
3. Why does WPA3-SAE change the effectiveness of wordlist auditing?

## Related notes

- [[Aircrack-ng-Tool]]
- [[Handshake-Concepts]]
- [[Capture-Quality]]
- [[Airodump-ng]]
- [[WPA2-Security]]
- [[WPA3-Limitations]]

## References

- [Aircrack-ng Documentation: aircrack-ng](https://www.aircrack-ng.org/doku.php?id=aircrack-ng) — Aircrack-ng project, current. Accessed 2026-11-25.
- [Aircrack-ng GitHub repository](https://github.com/aircrack-ng/aircrack-ng) — Aircrack-ng project, current. Accessed 2026-11-25.
- [IEEE 802.11i-2004: Medium Access Control Security Enhancements](https://standards.ieee.org/ieee/802.11i/4062/) — IEEE, 2004. Accessed 2026-11-25.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-25.
