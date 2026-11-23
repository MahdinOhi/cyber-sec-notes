---
title: Brute-Force Attacks
aliases:
  - Exhaustive Password Search
  - Brute Force Password Cracking
tags:
  - network-security
  - credential-attacks
  - cryptography
  - password-hashing
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Brute-Force Attacks

> [!info]+ Key idea
>
> A brute-force attack tries every candidate in a defined space until one works. Its cost is the size of that space divided by the rate at which candidates can be tested. Password hashing with a deliberately expensive, salted, memory-hard function is designed to make that rate small enough that exhaustive search becomes uneconomic.

> [!note]+ Prerequisites
>
> Read `[[Password-Guessing]]` and `[[Weak-Authentication]]` first, and compare `[[Dictionary-Attacks]]`. Some cryptography vocabulary (hash, salt, key derivation function) is used; it is explained where it first appears, and deeper treatment belongs in `04-Cryptography/` (path text; domain empty). Identity policy lives in `11-Identity-and-Access-Management/` (path text; domain empty).

---

## 1. Definition and Purpose

Brute force means exhaustive search. Given a space of possible secrets, the attacker enumerates candidates in a systematic order and tests each one. Unlike a dictionary attack, which uses a prepared list of likely candidates, brute force does not rely on guess quality. It relies on persistence and computing power.

In practice "brute force" is used loosely. A tool may combine a wordlist with rules that append digits, which is a dictionary attack with brute-force-style mutation. This note focuses on the exhaustive core: how big the space is, how fast it can be searched, and why hashing design changes the answer.

There are two settings, and they behave very differently.

- Online brute force submits candidates to a live service. Each attempt costs a network round trip and appears in logs. Rate limits and lockout apply.
- Offline brute force tests candidates against a captured verifier, such as a password hash. It needs no further interaction, generates no authentication logs at the target, and can run as fast as the hardware allows.

---

## 2. Keyspace and Entropy

### 2.1 Counting candidates

If a password of length L is drawn from an alphabet of size N, the number of possible passwords is N raised to the power of L.

```text
keyspace = N^L
```

The related measure, password entropy in bits, is the base-two logarithm of the keyspace.

```text
entropy_bits = L * log2(N)
```

Entropy describes uncertainty, not complexity in the abstract. A password chosen from a small set has low entropy even if it looks strange. A long passphrase made of common words can have high entropy if the words were chosen randomly, which is the idea behind the often-cited "correct horse battery staple" example.

Illustrative keyspaces, with entropy rounded to one decimal place:

| Alphabet | Size N | Length L | Keyspace | Entropy (bits) |
|---|---|---|---|---|
| Lowercase letters | 26 | 8 | 2.09 x 10^11 | 37.6 |
| Lowercase plus digits | 36 | 8 | 2.82 x 10^12 | 41.4 |
| Printable ASCII | 95 | 8 | 6.63 x 10^15 | 52.6 |
| Lowercase letters | 26 | 12 | 9.54 x 10^16 | 56.4 |
| Printable ASCII | 95 | 12 | 5.42 x 10^23 | 78.8 |

The practical lesson is that length matters more than symbol variety. Moving from 8 to 12 lowercase characters multiplies the space by 26 to the fourth power, roughly 457,000. Adding symbols to an 8-character password multiplies it by about 32. Length wins.

### 2.2 Expected work

If the correct password is uniformly distributed in the space of size K, the expected number of trials is K/2 and the worst case is K. The probability after n trials is approximately n/K. Uniformity is an assumption: real passwords are not uniform, which is why dictionary attacks usually beat exhaustive search.

---

## 3. Time Estimates

Time is keyspace divided by hash rate. The hash rate is the number of candidate verifications a system performs per second.

```text
time_seconds ≈ (keyspace / 2) / rate
```

The rates below are order-of-magnitude illustrations for fast, unsalted hashes on commodity hardware in roughly 2026. They are deliberately not presented as benchmarks: actual rates depend on the algorithm, the GPU or CPU model, optimisations, and power limits. Measure your own lab if you need a real number.

| Search rate | Candidates per second | 26^8, expected time | 95^12, expected time |
|---|---|---|---|
| Single CPU core, fast hash | about 1 x 10^7 | about 3 hours | about 2.7 x 10^9 years |
| Commodity GPU, fast hash | about 1 x 10^10 | about 10 seconds | about 2.7 x 10^6 years |

The first row shows why an 8-character lowercase password is unsafe against an offline attacker with a captured hash. The second row shows why a 12-character password from the full printable alphabet is effectively safe against pure exhaustive search, assuming no shortcut such as a reused password or a keylogger.

Two caveats matter. First, real attackers usually do not search uniformly; they start with likely candidates and often succeed far sooner. Second, a hash rate for a fast hash says nothing about the rate for a slow, memory-hard hash, which is the point of the next section.

The following flowchart shows the exhaustive loop. It is a conceptual model, not a runnable program.

```mermaid
flowchart TD
    A["Define alphabet N and length L"] --> B["Generate next candidate in order"]
    B --> C["Compute verifier with the same hash and salt"]
    C --> D{"Verifier equals captured value?"}
    D -->|No| B
    D -->|Yes| E["Candidate is the password"]
    B --> F{"All N^L candidates tried?"}
    F -->|Yes| G["Search exhausted, no match"]
```

---

## 4. Hashing Cost and Why It Exists

### 4.1 Fast hashes are the wrong tool for passwords

A cryptographic hash such as MD5, SHA-1, or SHA-256 is designed to be fast. That is correct for its original purpose, which is integrity checking and digital signatures. It is wrong for password storage, because fast means an attacker can test billions of candidates per second after stealing the hash database.

NTLM is a special case. Its password-derived key is effectively an unsalted MD4 hash of the password, which makes it extremely fast to test and is why captured NTLM material is so dangerous. See `[[NTLM-Relay-Fundamentals]]` and `[[Credential-Replay]]`.

### 4.2 Password hashing functions

A password hashing function, often called a password-based key derivation function when used to derive keys, is deliberately expensive. Common families are:

- PBKDF2, standardised in RFC 8018, with an iteration count;
- bcrypt, based on the Blowfish block cipher, with a cost parameter that doubles the work for each increment;
- scrypt, which adds memory cost to make GPU and custom-hardware attacks harder;
- Argon2, the winner of the Password Hashing Competition, standardised in RFC 9106, with independent controls for memory, iterations, and parallelism.

The cost parameter sets how much work one verification requires. A bcrypt cost of 12, for example, may take on the order of hundreds of milliseconds on a typical CPU. That sounds small, but it reduces a rate from billions per second to a handful per second, changing a ten-second attack into a multi-century one for an eight-character password.

Cost must be calibrated. Too low and offline cracking is feasible; too high and legitimate logins overload the server and enable denial of service. NIST SP 800-63B and OWASP password storage guidance describe how to choose and review parameters.

### 4.3 Salting

A salt is a random value stored alongside the hash and included in every verification. Its purposes are:

- to prevent identical passwords from producing identical hashes, so one cracking run cannot reveal all users with the same password;
- to defeat precomputed lookup tables, often called rainbow tables;
- to force a separate exhaustive search for each account.

The salt does not need to be secret. It needs to be unique and random per password. A shared salt across a whole database provides almost no benefit.

### 4.4 Memory hardness

Attackers use GPUs and application-specific integrated circuits because password hashing involves repeated simple operations. Memory-hard functions such as scrypt and Argon2 require a large working set, so the attacker must also provide large amounts of memory for every parallel guess. This narrows the gap between a defender's server and an attacker's specialised hardware.

---

## 5. Offline Versus Online: Comparison

| Property | Online brute force | Offline brute force |
|---|---|---|
| Target interaction | Every candidate sent to the service | None after the verifier is captured |
| Speed limit | Network latency and rate limits | Hardware and hash cost only |
| Logs at target | Every attempt is logged | No authentication logs |
| Detection | Volume, timing, identity logs | Detect how the verifier was obtained, not the cracking |
| Lockout | Applies | Does not apply |
| Typical prerequisite | Reach to the login endpoint | stolen hash database, dumped LSASS, captured NTLM response |
| Main defence | MFA, throttling, monitoring | slow salted hashing, credential protection, MFA |

The asymmetry is important. Defenders often focus on the login endpoint, but an offline attack starts earlier: with hash theft. Once an attacker has a verifier, the only remaining controls are hashing cost, MFA, and the time value of the stolen credential.

---

## 6. Normal and Abnormal Behaviour

Offline cracking produces no network traffic at the target, so "normal versus abnormal" must be observed on the endpoint that holds credentials.

Normal behaviour on a Windows host includes lsass.exe being accessed by authorised security software. Abnormal behaviour includes:

- an unexpected process opening a handle to lsass.exe with broad access rights;
- copying of the SAM hive or the Active Directory database `ntds.dit` to a temporary location;
- creation of a large memory dump file;
- a new local account with administrative privileges created by an unmanaged process;
- high CPU or GPU utilisation on a host that normally does not perform such work.

On Linux, abnormal behaviour includes unexpected reads of `/etc/shadow` and unknown processes running password-cracking binaries. These are hypotheses to investigate, not proof on their own; security tools can produce similar events legitimately.

---

## 7. Detection

### 7.1 Detection of the prerequisite

Because the cracking itself is invisible, detection focuses on acquisition.

- Windows Security event 4656 with a handle requested to `lsass.exe`, correlated with the requesting process. Sysmon event 10 records process access and is more readable for this purpose.
- Windows event 4662 for directory service access when a domain database is read.
- File creation events for `ntds.dit`, `sam`, `system`, or large `.dmp` files in unusual directories.
- Linux audit rules (auditd) watching `/etc/shadow` and `/etc/passwd` for reads by unexpected processes.

Example auditd rule:

```text
-w /etc/shadow -p r -k password_hash_access
```

This watches the shadow file for read access and tags matching events with the key `password_hash_access`. Query them with `ausearch -k password_hash_access`. Requires root on the lab host and the auditd service.

### 7.2 Wireshark and TShark

Network capture can reveal the transfer of a stolen hash database or a tool download, but it cannot reveal local guessing. A useful lab filter is to look for large SMB transfers of files with the expected names.

```text
smb2.filename contains "ntds" || smb2.filename contains "sam"
```

```bash
# Purpose: list SMB file names seen in a lab capture.
tshark -r lab-capture.pcapng -Y 'smb2.filename' -T fields -e smb2.filename | sort -u
```

This requires only read access to the capture. It is a hunting aid, not a definitive test; legitimate backup traffic produces the same names.

### 7.3 Suricata and Zeek

```suricata
alert smb any any -> any any (msg:"LAB SMB access to ntds.dit"; smb2.filename; content:"ntds.dit"; nocase; sid:1000501; rev:1;)
```

This rule matches an SMB file name containing `ntds.dit`. It needs SMB protocol detection enabled, which is the default in Suricata 7.x. Verify with `suricata -T` and replay a lab capture.

Zeek's `smb_files.log` records file names and operations when SMB analysers are loaded. A script that raises a notice for a sensitive name follows the same pattern as earlier notes and is left as an exercise in the lab report.

### 7.4 Online variant detection

If exhaustive attempts are sent to a live service, the detection in `[[Password-Guessing]]` applies: rate per source, rate per account, login endpoint volume, and identity logs.

---

## 8. Prevention and Mitigation

1. Use a modern password hashing function: Argon2id, scrypt, or bcrypt; PBKDF2 with a high iteration count where compatibility requires it. See RFC 9106 and OWASP guidance.
2. Use a unique random salt per password.
3. Tune the cost parameter to the hardware, and review it as hardware improves.
4. Add MFA so a successfully cracked password is not sufficient.
5. Screen passwords against known-compromised lists, as recommended by NIST SP 800-63B.
6. Encourage long unique passwords or passphrases so exhaustive search is not the easiest route.
7. Protect credential stores: restrict access to LSASS memory, enable Windows Credential Guard, use Protected Users for privileged accounts, limit domain controller access, and monitor the events in section 7. Microsoft documents these controls in its credential protection guidance.
8. Avoid storing credentials in reversible form, and never reuse a password hash as an authentication token where a challenge-response or ticket is available.
9. Monitor for the prerequisite behaviours rather than expecting to see the cracking itself.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04, hashcat 6.x, Python 3.11+, TShark 4.x. Network `192.168.56.0/24`, no external connectivity required. Dummy password `Lab-Only-Password-123`.

1. Snapshot the VM and confirm the lab has no route to production networks.
2. Generate your own hash locally, for example with Python's `hashlib`, and write it to a text file you own. Do not download real leaked hashes.
3. Create a small wordlist containing only lab-generated values, including the dummy password.
4. Run a dictionary-style cracking job to demonstrate that a known candidate is found immediately, then run an exhaustive job limited to a deliberately tiny keyspace so it finishes in seconds. A representative command form is `hashcat -m 0 -a 3 lab_hash.txt '?l?l?l?l'`, which tries four lowercase letters for a raw MD5 hash. Confirm the mode number and syntax against the installed hashcat documentation before use; these vary by version.
5. Repeat with a hash produced by a slow function such as bcrypt or Argon2id and record the dramatic drop in attempts per second. Use a small password so the demonstration completes.
6. Verify that two different salts produce different hashes for the same password.
7. Clean up: delete the hash file, wordlist, and any captured output; restore the snapshot.

> [!warning]+ Scope
>
> All hashes in this exercise must be generated from passwords you created. Never crack hashes from a real breach dump or from a system you do not own. High CPU or GPU utilisation can affect other work on the host; limit the job duration.

---

## 10. Limitations and Misconceptions

- Exhaustive search is rarely the first choice of a real attacker. Dictionary and rule-based attacks succeed faster against human-chosen passwords; see `[[Dictionary-Attacks]]`.
- Entropy calculations assume random selection. A 20-character phrase from a famous quote has far less entropy than the arithmetic suggests.
- Salting stops precomputation and cross-account reuse but does not make a weak password strong.
- A slow hash protects a stolen database; it does not protect against phishing, keylogging, or a password typed into a fake portal.
- MFA is not a hashing control. It is an independent layer that changes the value of a correct guess.

---

## References

- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF, September 2021. Accessed 2026-11-23.
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — IETF, January 2017. Accessed 2026-11-23.
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017 (revision 3, 2024). Accessed 2026-11-23.
- [OWASP Cheat Sheet Series: Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [hashcat documentation](https://hashcat.net/wiki/doku.php?id=hashcat) — hashcat project, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Brute Force: Password Cracking, T1110.002](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-23.
- [Microsoft Learn, Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
