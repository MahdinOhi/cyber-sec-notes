---
title: Dictionary Attacks
aliases:
  - Wordlist Password Attack
  - Rule-Based Password Cracking
tags:
  - network-security
  - credential-attacks
  - password-cracking
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Dictionary Attacks

> [!info]+ Key idea
>
> A dictionary attack tries passwords from an ordered list of likely candidates rather than searching every possibility. Rule-based mutation expands a small list into a much larger space by applying common human habits, such as capitalising the first letter or appending a year. It works because people choose predictable passwords far more often than random ones.

> [!note]+ Prerequisites
>
> Read `[[Password-Guessing]]` and `[[Brute-Force-Attacks]]` first. The cryptography terms used here are defined on first use and treated in depth in `04-Cryptography/` (path text; domain empty). All cracking exercises use hashes you generate yourself in an isolated lab.

---

## 1. What a Dictionary Attack Is

A dictionary attack is a search over a prepared list of candidate passwords, called a wordlist or dictionary. The list may contain ordinary words, names, sports teams, common passwords, or values collected from a specific target. Each entry is tested against a verifier until one matches.

The attack is fundamentally different from exhaustive brute force. Exhaustive search assumes nothing about how the password was chosen and walks through a space such as all eight-character lowercase strings. A dictionary attack assumes the password is something a person would choose and tries those first. The assumption is usually correct, so dictionary attacks succeed much faster in practice.

The effectiveness comes from the shape of real password distributions. A small number of values, such as common passwords and simple variations, covers a large fraction of real accounts. This is why NIST SP 800-63B recommends screening new passwords against lists of known-compromised values: those are exactly the values an attacker tries first.

### 1.1 Wordlist sources

Wordlists can be built from several kinds of material.

- General word lists, such as dictionary files shipped with a Linux distribution.
- Security-focused collections, such as the SecLists project, which gathers many lists for authorized testing.
- Target-specific material, such as a company name, product names, local sports teams, or words from public pages about the organisation. This is the basis of targeted wordlist generation.
- Values from previous breaches. These are public leaked datasets and are widely discussed in research and training. They must never be used to attack real accounts; in a lab, generate your own small list instead.

> [!warning]+ Never collect real credentials
>
> Do not download breach dumps, do not scrape credential lists from live services, and do not test any candidate against an account you do not own. A lab wordlist of twenty values you invented is sufficient to learn every concept in this note.

---

## 2. Rule-Based Mutation

A wordlist alone misses common variations. People rarely use a bare dictionary word; they add a digit, capitalise a letter, or substitute a symbol. Rule-based mutation applies a sequence of transformations to every word, expanding a modest list into a large candidate space at very little storage cost.

Common transformations include:

- appending or prepending digits, such as `1`, `123`, or a four-digit year;
- capitalising the first letter, or converting the whole word to upper case;
- substituting characters, such as replacing `a` with `@`, `e` with `3`, or `o` with `0`, often called leetspeak;
- reversing or duplicating the word;
- appending a common suffix such as `!` or `2024`;
- combining two words from the list.

A rule engine applies a short program to each word. In hashcat, rules are written as compact token strings. The following table shows a few representative tokens; confirm the complete syntax against the installed hashcat documentation because rule sets evolve.

| Token form | Effect on input word |
|---|---|
| `:` | No change, emit the word as is |
| `u` | Convert all letters to upper case |
| `l` | Convert all letters to lower case |
| `c` | Capitalise the first letter and lower case the rest |
| `r` | Reverse the word |
| `d` | Duplicate the word |
| `$X` | Append the character X |
| `^X` | Prepend the character X |
| `sXY` | Replace every occurrence of X with Y |

An illustrative rule file for a lab might contain the following lines. It is intentionally tiny so a reader can follow each transformation.

```text
:
c
c $1
u $1 2 3
s a 4 $2 0 2 6
d
```

Read line by line: emit unchanged; capitalise; capitalise and append `1`; upper case and append `123`; replace `a` with `4` and append `2026`; duplicate. Applied to the lab word `router`, the third line produces `Router1`. The fifth line produces `router2026` after substitution only if the letter is present, which it is not in this example; with `data` it would produce `d4t42026`.

Rule order matters. Efficient crackers generate candidates in rough order of likelihood and stop when the target is found or the budget expires. A rule set with a high hit rate saves enormous time compared with blind search.

### 2.1 Hybrid and combinator attacks

Two further modes are worth naming.

- A combinator attack joins two words from one or two lists, producing candidates such as `bluelab` from `blue` and `lab`.
- A hybrid attack combines a wordlist with a mask, appending or prepending a small exhaustive pattern. For example, `labword` followed by four digits is a wordlist search over roughly ten thousand variants rather than a full keyspace search.

These modes sit between dictionary and brute force, and they illustrate why the boundary between the two categories is fuzzy.

---

## 3. Offline Cracking Concepts

The dictionary or rules are only half of the picture. An offline cracking run needs three inputs.

1. A verifier, such as a password hash captured from a system you own or generated in the lab.
2. The salt and any algorithm parameters, which are usually stored beside the verifier.
3. A candidate generator, which is the wordlist plus rules or a mask.

For each candidate, the tool runs the same password hashing function the target used and compares the result with the stored verifier. A match means the candidate is the password.

The cost per candidate depends on the hashing function. A fast unsalted hash such as raw MD5 or the NTLM password-derived key allows very high rates. A slow memory-hard function such as Argon2id allows far fewer attempts per second. This is why the same wordlist can crack one verifier in seconds and fail on another after hours. See `[[Brute-Force-Attacks]]` for the hashing-cost analysis.

The practical measure of a wordlist is its hit rate against a set of passwords, not its size. A list of 10,000 well-chosen values often outperforms a list of a million random strings, because human password choices are concentrated.

---

## 4. Normal and Abnormal Behaviour

On the network, dictionary attacks against a live service look like the online guessing described in `[[Password-Guessing]]`: repeated login attempts with a distinctive pattern. Offline cracking produces no target traffic at all.

On the endpoint that runs the cracking, abnormal behaviour includes:

- a process such as a hashcat binary running with a wordlist and a hash file as arguments;
- sustained high CPU or GPU utilisation from an unusual process;
- a recently created hash file or wordlist in a temporary directory;
- command-line history containing references to credential files;
- a Python process reading a file of hashes and looping over a wordlist.

These are leads, not proof. A penetration tester working under authorisation and a malicious actor produce identical process behaviour; the difference is permission and context.

---

## 5. Mechanism, Prerequisites, and Impact

Prerequisites for a dictionary attack are:

- a verifier that can be tested offline, or an online endpoint with weak throttling;
- a wordlist and, optionally, rule definitions;
- enough compute time to cover the intended portion of the list.

Root cause is human predictability combined with weak credential storage. If passwords are chosen from a small, familiar space, and the verifier can be obtained and tested quickly, the password offers little protection.

Impact mirrors other credential attacks: account access, lateral movement, privilege escalation, and the reuse of a recovered password on other systems. A recovered service account password can be especially damaging because service accounts are often over-privileged and excluded from normal MFA policies.

---

## 6. Detection

### 6.1 Endpoint detection

Because offline cracking is invisible to the network, endpoint telemetry is the primary detection surface.

- Sysmon event 1 records process creation with command line. Alert on command lines containing known cracking tool names together with hash-file arguments.
- Sysmon event 10 and Windows event 4656 detect access to LSASS memory, which often precedes hash acquisition.
- File integrity monitoring on directories where stolen hash databases are commonly staged.
- Linux auditd rule for wordlist or hash file access, for example a watch on a suspected staging directory.

```text
-w /tmp -p wa -k temp_write_activity
```

This watches the temporary directory for writes and tags events with `temp_write_activity`. It is broad and will be noisy, so use it on a lab host or scope it to a specific path. Requires root and auditd.

### 6.2 Wireshark and TShark

Network capture can show the transfer of a hash file to the cracking host. A lab filter for SMB file writes follows.

```text
smb2.filename contains "hash" || smb2.filename contains "dump"
```

```bash
# Purpose: list SMB write operations and file names in a lab capture.
tshark -r lab-capture.pcapng -Y 'smb2.cmd == 8' -T fields -e smb2.filename | sort -u
```

SMB command 8 corresponds to a file write in the SMB2 command set. Confirm the command mapping against the Wireshark display filter reference for your version. The command needs only read access to your own capture.

### 6.3 Suricata

```suricata
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB Possible hash upload to lab collector"; http.method; content:"POST"; http.uri; content:"/upload"; nocase; content:"hash"; sid:1000601; rev:1;)
```

This is a deliberately narrow lab example: a POST to an upload path whose content mentions `hash`. Real detection relies on data-loss controls and endpoint logs rather than a single signature. Validate the rule with `suricata -T` before use.

### 6.4 Identity logs

Once a cracked password is used, it appears as a successful authentication. Look for a success after a long history of failures, a login from a new location, or the same password succeeding across several accounts. Those signals belong in the identity provider logs described in `11-Identity-and-Access-Management/` (path text).

---

## 7. Prevention and Mitigation

1. Screen new passwords against known-compromised wordlists and targeted organisation-specific terms. NIST SP 800-63B explicitly recommends this.
2. Require long, unique passwords so a target-specific wordlist is unlikely to contain them.
3. Enforce MFA so a recovered password is not immediately usable.
4. Use Argon2id, scrypt, or bcrypt with appropriate cost and unique salts so a captured verifier cannot be tested quickly.
5. Protect credential stores and memory, including Credential Guard, restricted administrative access, and monitoring of LSASS access on Windows.
6. Avoid predictable service account names and never use the company name, product name, or a date as a password basis.
7. Rotate credentials that may have been exposed and verify they were not reused.
8. Monitor endpoint process creation and the events in section 6.
9. Run authorized password audits in a controlled way, with documented scope and rate limits, so weak passwords are found before an attacker finds them.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04, hashcat 6.x, Python 3.11+, Sysmon on a Windows 11 23H2 lab VM, Suricata 7.x. Network `192.168.56.0/24`, dummy password `Lab-Only-Password-123`.

1. Snapshot the lab VM and confirm there is no route to a production network.
2. Create a wordlist of twenty entries you invented, including `labonly` as a base word and the dummy password itself.
3. Create a tiny rule file with the lines shown in section 2 and apply it to the wordlist. Predict the outputs before running the tool.
4. Generate a raw hash of a value you choose locally and place it in a file you own. Run a dictionary attack with the rule file and confirm the candidate is found. Use the mode and syntax documented by the installed hashcat version.
5. Generate a bcrypt or Argon2id hash of the same value and repeat with a tight time budget. Record the difference in attempts completed.
6. On the Windows lab VM, confirm Sysmon records the cracking process command line, and write a detection query for it.
7. Replay a lab capture containing a file transfer and run the TShark command in section 6.2.
8. Clean up: delete wordlists, hashes, rules, and captures; restore snapshots.

All values are lab-only. Do not use a breach corpus or any real account in this exercise.

---

## 9. Limitations

- A dictionary attack cannot find a password that is absent from the list and not reachable by the rules. Its strength is also its weakness: it encodes assumptions about human behaviour.
- High hit rates reported for public password lists do not apply uniformly to every target; language and culture affect choices.
- Rule sets can generate duplicate candidates, so a large rule file is not the same as a large effective space.
- Offline cracking leaves no trace at the target, so detection depends entirely on how the verifier was obtained and on endpoint telemetry.
- A slow hash changes the economics but does not make a poor password acceptable, especially when MFA is absent.

---

## References

- [hashcat documentation and rule syntax](https://hashcat.net/wiki/doku.php?id=rule_based_attack) — hashcat project, current. Accessed 2026-11-23.
- [SecLists repository](https://github.com/danielmiessler/SecLists) — Daniel Miessler and contributors, current. Accessed 2026-11-23.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF, September 2021. Accessed 2026-11-23.
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017 (revision 3, 2024). Accessed 2026-11-23.
- [OWASP Cheat Sheet Series: Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Brute Force: Password Cracking, T1110.002](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
- [Microsoft Learn, Sysmon overview](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-23.
