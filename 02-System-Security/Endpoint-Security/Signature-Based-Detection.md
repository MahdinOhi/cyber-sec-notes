---
title: Signature-Based Detection
aliases:
  - Signature Detection
  - Signature-Based Malware Detection
tags:
  - system-security
  - endpoint-security
  - detection
  - malware
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Signature-Based Detection

> [!info]+ Key idea
>
> Signature-based detection identifies malware by comparing a file or a piece of data against a catalogue of known patterns: hashes of known-bad files, characteristic byte sequences, or rules describing strings and structure. It is fast, precise, and mature, but it only recognises what someone has already seen and written a signature for.

## What a signature is

A signature is a compact description of a known malicious object. The idea mirrors biological immune recognition (or, more usefully, a "wanted" list): instead of understanding everything about a program, the detector stores a distinctive feature of each known threat and checks whether that feature is present.

The first antivirus products in the late 1980s used simple byte strings, and the basic idea has not changed. What has changed is the sophistication of the features and the speed of distribution. A modern engine combines several signature families with reputation and behaviour, but the signature layer remains the fastest way to answer "have we seen this exact thing before?"

> [!note]+ Place in the detection stack
>
> This note explains the signature mechanism in detail. Heuristic scoring and generic detection are in [[Heuristic-Detection]], sequence-based detection is in [[Behavioral-Detection]], and the combined pipeline plus the four-method comparison table is in [[Malware-Detection-Fundamentals]].

## Signature families

### Hash signatures

A cryptographic hash (a fixed-length digest computed from data, such that changing the data changes the digest) is the simplest signature. If a file's SHA-256 hash equals the hash of a known malware sample, the identification is essentially certain.

- MD5 and SHA-1 are fast but have known collision weaknesses (two different inputs can produce the same digest), so they should not be used for security-critical uniqueness. They survive in legacy signature sets and for compatibility.
- SHA-256 is the current standard for malware identification and file integrity.
- IMPHASH (import hash) is a hash of a Windows executable's import table, the list of functions it loads from DLLs. Two different samples built from the same code often share an IMPHASH, which makes it useful for finding variants even when the file bytes differ. Sysmon can record IMPHASH alongside other hashes.

Hash matching is exact. That is its strength (no ambiguity) and its weakness (a single changed byte defeats it). Hash sets work well for known samples, known-good files (allow-listing), and for quickly resolving a file found during an investigation.

### Byte-pattern signatures

Instead of hashing the whole file, the engine looks for a distinctive string of bytes at a known offset or anywhere in the file. A pattern can include wildcards and ranges, for example "the bytes `4D 5A` at the start, then within 512 bytes the ASCII string `svchost`, followed anywhere by this 12-byte sequence." Scanning a file means sliding a matching window through its contents and comparing against an indexed pattern set.

Byte patterns survive small modifications better than whole-file hashes, because changing one unrelated part of the file does not break the pattern. They are also cheap to evaluate with efficient string-searching data structures, which is why they remain the workhorse of antivirus scanning.

### YARA rules

YARA is an open-source tool and rule language (originally developed by VirusTotal) for describing malware families by patterns. A YARA rule combines string definitions with a Boolean condition. Strings can be plain text, hexadecimal byte sequences with wildcards and jumps, or regular expressions. Conditions can require a number of strings, their positions, file size, imported modules, and metadata checks.

```yara
// Illustrative YARA rule — dummy family name, lab use only
rule Lab_FakeRansom_Note_Dropper {
    meta:
        description = "Detects a lab-only simulated ransomware note dropper"
        author      = "lab-student"
        date        = "2026-11-23"
    strings:
        $mz    = { 4D 5A }                 // PE executable header
        $note  = "YOUR FILES ARE ENCRYPTED" ascii wide nocase
        $ext   = ".lockedlab" ascii wide
        $key   = { 8B 45 ?? 83 C0 04 }    // ?? is a wildcard byte
    condition:
        $mz at 0 and
        2 of ($note, $ext, $key) and
        filesize < 2MB
}
```

Line by line: `meta` holds documentation only and never affects matching. `$mz` is a hex string for the two-byte DOS/PE marker `MZ`. `$note` is a text string with modifiers: `ascii` and `wide` match both single-byte and UTF-16 encodings, and `nocase` ignores case. `$ext` matches the fictitious extension. `$key` uses `??` as a wildcard for any byte. The `condition` requires the file to be a PE, to contain at least two of the three payload strings, and to be smaller than 2 MB. Rules are evaluated by a matching engine; a rule that matches many unrelated files is "noisy" and is a common source of false positives.

### Generic and family signatures

Vendors also write signatures that describe a family rather than one sample, for example "a PE that imports `CreateRemoteThread`, contains this obfuscated string, and has these section names." This overlaps with heuristics (see [[Heuristic-Detection]]) and is often where signature and heuristic approaches blur. The distinguishing feature is that a signature is a human-authored rule about specific observable features, whereas a heuristic is typically a weight or score applied across many features.

## How signature scanning works

```mermaid
flowchart TD
    A["File or memory object"] --> B["Pre-scan: identify type, unpack if supported"]
    B --> C{"Cache lookup<br/>known hash?"}
    C -->|"Known clean"| D["Skip - clean"]
    C -->|"Known malicious"| E["Detect and remediate"]
    C -->|"Unknown"| F["Match hash sets and byte patterns"]
    F --> G{"Match found?"}
    G -->|"Yes"| E
    G -->|"No"| H["Pass to heuristic, behaviour, and cloud reputation layers"]
```

The engine first identifies the file type and, where possible, unpacks or decompresses it so patterns inside are visible. It then checks caches and hash sets, which is extremely fast, before running the more expensive pattern matching. Anything unmatched falls through to the other detection layers. Signature definitions (often called "definitions" or "signatures") are updated frequently; a stale signature set is a common cause of missed detections, which is why update monitoring matters.

## Strengths

- Speed. Hash and pattern lookups are cheap enough to run on every file access in real time.
- Precision. A hash match to a known malicious sample has an extremely low false-positive rate.
- Explainability. An analyst can see exactly which rule matched and why, which makes reporting and tuning straightforward.
- Mature tooling and sharing. YARA, ClamAV, and vendor signature formats are well understood, and indicators can be exchanged as structured threat intelligence.
- Effective against mass malware and known toolkits, which is still the majority of day-to-day detections.

## Limitations of antivirus and signature detection

> [!warning]+ Stated without ambiguity
>
> Signature-based antivirus cannot, by itself, detect a genuinely new attack for which no signature exists. It cannot reliably detect fileless malware that never writes a scannable file, malware that exists only in memory, or an attack carried out entirely with legitimate administrative tools. It does not stop a compromised account, a misconfiguration, or a vulnerability exploit that runs without dropping a known binary. A clean scan is evidence that no known signature matched; it is not evidence that the system is not compromised.

Specific evasion and coverage problems include:

- Polymorphism and metamorphism. Malware can change its bytes on each copy (polymorphism) or rewrite its own code while preserving behaviour (metamorphism), so a sample-specific hash or byte pattern no longer matches.
- Packing and encryption. Compressors and encryptors hide the payload's bytes. engines can unpack common packers, but custom packing defeats pattern matching until a signature is written for the unpacked sample or a behaviour rule catches it.
- Fileless and in-memory techniques. Scripts running from the registry, code injected into a legitimate process, and memory-only payloads leave no new executable file for a file scanner to fingerprint.
- Living off the land. Using `powershell.exe`, WMI, or signed system tools produces no malicious file signature at all.
- Zero-day exploits. The first use of a new exploit has no signature by definition.
- Collision and trust issues. MD5/SHA-1 collisions can theoretically be abused to disguise content, and a signature that is too generic (for example, matching a common code string) can flag legitimate software.
- Update lag. Between a new sample appearing and signatures being published and deployed, systems are exposed. Cloud reputation and behaviour detection narrow this gap but do not remove it.
- Encrypted and archived content. Patterns inside encrypted archives or TLS-protected downloads are invisible at the endpoint unless the engine sees the content after decryption.

These limitations are why the industry moved from "antivirus" to layered endpoint protection. [[Antivirus]] and [[Anti-Malware]] introduce that evolution; [[Malware-Detection-Fundamentals]] shows how signatures combine with heuristics, behaviour, and telemetry.

## Practical use and verification

The examples below use dummy files and run in an isolated lab. Windows commands assume Windows 11 23H2 or Server 2022 with the Defender module; Linux commands assume Ubuntu 24.04 with ClamAV installed.

### Windows: compute and compare a file hash

```powershell
# Requires: PowerShell 5.1 or 7; read-only
# Purpose: compute SHA-256 for a file and compare with an expected lab value
$file = 'C:\Lab\suspicious-sample.bin'
$actual = (Get-FileHash -Path $file -Algorithm SHA256).Hash
$expected = '0000000000000000000000000000000000000000000000000000000000000000'
"Computed : $actual"
"Expected : $expected"
if ($actual -eq $expected) { 'MATCH: known-bad hash' } else { 'NO MATCH: hash not in this lab list' }
```

`Get-FileHash -Algorithm SHA256` computes the digest; `-Path` accepts a file. The expected value here is a dummy all-zero placeholder, so the result will be "NO MATCH" unless you replace it with a real value from your own lab. Verify the hash independently with `certutil -hashfile $file SHA256`. A "file not found" error means the path is wrong; "access denied" usually means you need to run as the file's owner or as administrator.

### Windows: review Defender detections

```powershell
# Requires: elevated PowerShell; Microsoft Defender Antivirus active
Get-MpThreatDetection |
    Select-Object InitialDetectionTime, ThreatID, Resources, ActionSuccess |
    Sort-Object InitialDetectionTime -Descending |
    Format-Table -Wrap -AutoSize
```

`Get-MpThreatDetection` returns past detections; `Select-Object` keeps time, threat identifier, affected resources, and whether remediation succeeded. `Sort-Object` shows newest first. An empty result is normal on a clean lab. If the cmdlet is not recognised, the Defender module is absent (for example, a third-party antivirus replaced it). See [[Microsoft-Defender-Antivirus]] for the full set of Defender cmdlets and [[Windows-Event-Logs]] for where detections are recorded.

### Linux: run ClamAV against a lab directory

```bash
# Requires: clamav and clamav-freshclam installed; Ubuntu 24.04
# Purpose: update signatures, then scan a lab directory and write a report
sudo freshclam                      # download current signature databases
clamscan --infected --recursive /home/labuser/Downloads \
  --log=/tmp/clamscan-lab.log       # scan files, log only detections
tail -n 20 /tmp/clamscan-lab.log    # verify the result
```

`freshclam` updates the virus definitions; it needs network access and root privileges because databases live under `/var/lib/clamav`. `clamscan --infected` prints only infected files, `-r` recurses into subdirectories, and `--log` writes results to a file. `tail` verifies the report. A clean scan ends with a summary containing `Infected files: 0`. Common errors: "Can't open /var/lib/clamav/daily.cvd" means signatures are missing (run `sudo freshclam`); "Permission denied" on a log path means choose a writable location. Note that ClamAV's signature formats include `.hdb` (MD5 hash), `.sha256.hdb`, and `.ndb` (byte pattern with wildcards), which are the Linux equivalent of the families described above.

### Verify a YARA rule

```bash
# Requires: yara installed (apt install yara on Ubuntu 24.04)
# Save the illustrative rule above as /tmp/lab_rule.yar first
yara /tmp/lab_rule.yar /home/labuser/Downloads
```

`yara` takes a rule file and a target file or directory. Output is one line per match, showing rule name and target path. No output means no rule matched; verify the rule compiles by running `yara /tmp/lab_rule.yar /bin/ls` (it should simply return nothing, not a syntax error). A syntax error names the offending line. Never run detection rules against systems you do not own or administer.

## Advanced considerations

- Signature quality assurance matters as much as coverage. Vendors test new rules against large corpora of clean software to measure false-positive rates before shipping them.
- Performance depends on pattern indexing and file-type filtering: scanning a JPEG against PE-specific rules wastes time, so engines route files by type.
- Signature update cadence is a security metric. Monitor the age of the definition set, not just whether updates are enabled.
- Hashes are also detection data outside antivirus: Sysmon records file hashes, Windows Defender can compute them (	Set-MpPreference -EnableFileHashComputation), and analysts use them to pivot across a SIEM.
- Modern products send unknown files' hashes and metadata to cloud reputation services, effectively extending the signature set to millions of samples without shipping them all to the endpoint. This raises privacy considerations discussed in [[Endpoint-Telemetry]].
- YARA is widely used beyond antivirus: in EDR products for memory scanning, in sandboxes for classification, and in threat-intelligence workflows to share family descriptions.

## Summary

Signature detection matches files against known-bad hashes, byte patterns, and human-authored rules such as YARA. It is fast, precise, explainable, and indispensable, but structurally blind to novel, polymorphic, fileless, and trusted-tool attacks. Treat a clean scan as limited evidence. Layer signatures with heuristics, behavioural analysis, and telemetry, and keep signature freshness under active monitoring.

## References

- [YARA documentation](https://yara.readthedocs.io/en/stable/) — VirusTotal / Google, current. Accessed 2026-11-23.
- [ClamAV documentation](https://docs.clamav.net/) — ClamAV Team / Cisco, current. Accessed 2026-11-23.
- [FIPS 180-4: Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4) — National Institute of Standards and Technology, 2015 (with 2022 revision). Accessed 2026-11-23.
- [Get-FileHash (Microsoft.PowerShell.Utility)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) — Microsoft Learn, current. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
