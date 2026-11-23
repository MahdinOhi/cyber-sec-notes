---
title: Antivirus
aliases:
  - Antivirus Software
  - AV Scanning
tags:
  - system-security
  - endpoint-security
  - antivirus
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Antivirus

> [!info]+ Key idea
>
> Antivirus software finds and stops known malicious software, mainly by comparing files against signatures and by applying rules that flag suspicious file characteristics. It is a mature and necessary control, but it is not sufficient on its own: it cannot reliably stop unseen threats, fileless attacks, or misuse of legitimate tools.

This note explains where antivirus came from, how signature scanning works, the difference between on-access and on-demand scanning, what quarantine means, and how to check and drive antivirus from the command line on Windows and Linux. It also states the limitations plainly, because misunderstanding them is one of the most common errors in endpoint security.

---

## History and evolution

The first antivirus programs appeared in the 1980s, when personal computers began spreading floppy-disk viruses. Early tools were simple: they looked for a distinctive byte sequence in a known virus and removed it. As malware multiplied, vendors built large signature databases and added heuristic rules to catch variants.

The 1990s and 2000s brought email worms and networked malware, and antivirus became a standard corporate control. Scanners grew more complex: they unpacked archives, emulated code, and checked files against reputation services. The 2010s saw the rise of ransomware and fileless techniques, which pushed the industry toward behavioural detection and EDR ([[Endpoint-Detection-and-Response]]).

Today the word antivirus is used in two ways:

- Narrowly, for the classic file-scanning engine that looks for malicious files.
- Broadly, as a synonym for any anti-malware product, which is imprecise. [[Anti-Malware]] explains the wider category.

> [!note]+ Name changes
>
> Microsoft's built-in product is called Microsoft Defender Antivirus on current Windows versions. Older notes and commands sometimes call it Windows Defender. They refer to the same basic component; the command-line tool keeps the name `MpCmdRun.exe`.

---

## How signature scanning works

A signature is a pattern that identifies a known threat. Antivirus engines maintain a database of these patterns and compare scanned objects against it.

Common signature forms include:

- Hash signatures: a cryptographic hash (a fixed-length fingerprint such as SHA-256) of a known malicious file. An exact hash match is very reliable but breaks if even one byte changes.
- Byte-sequence signatures: a distinctive string of bytes found in a malware family. These tolerate small changes elsewhere in the file.
- File-metadata signatures: rules about size, section names, import tables, or certificate information.
- YARA rules: a flexible pattern language used by analysts to describe malware families by text or binary patterns.

The engine also handles containers. A scanned object may be a ZIP archive, an email attachment, a compiled document with macros, or an installer. The engine unpacks or parses these, scans the contents, and applies size and depth limits to avoid denial of service.

```mermaid
flowchart TD
    F["File to scan"] --> P["Parse or unpack container"]
    P --> H{"Hash in known-malicious list?"}
    H -->|"Yes"| M["Malicious verdict"]
    H -->|"No"| B{"Byte-pattern match?"}
    B -->|"Yes"| M
    B -->|"No"| R{"Heuristic rules triggered?"}
    R -->|"Yes"| S["Suspicious verdict - may alert or block"]
    R -->|"No"| C["Clean verdict"]
    M --> A["Action: clean, quarantine, or delete"]
    S --> A
```

The diagram is a simplification. Real engines also consult reputation (how common and trusted a file is), cloud lookups, and emulation. The key point is that the early stages are exact matching and the later stages are probabilistic. A clean verdict means "no rule matched", not "proven harmless".

### Signature updates

Because signatures describe known threats, the database must be updated frequently. Updates are usually delivered in small incremental packages. An outdated database is a serious gap: a device can be fully protected in configuration but blind to a threat discovered last week. Checking signature age is therefore part of every health check.

> [!warning]+ Never disable updates to save bandwidth
>
> Delaying signature updates trades a small saving for a large, invisible risk. If bandwidth is a concern, use a local update source or a managed distribution point rather than turning updates off.

---

## On-access versus on-demand scanning

Antivirus scanning happens in two modes, and confusing them causes mistakes in both configuration and troubleshooting.

### On-access scanning

On-access scanning (also called real-time protection) checks files as they are opened, written, or executed. It is integrated with the filesystem and process-creation paths so it can stop an action before it proceeds.

How it works conceptually:

1. A process requests to open or run a file.
2. The filesystem filter intercepts the request.
3. The scanner checks the file against signatures and rules, sometimes with a short cache so recently scanned clean files are not rescanned.
4. If the verdict is malicious, the request is denied and the file is remediated.
5. Otherwise the operation continues.

Because it sits in the data path, on-access scanning must be fast. Short timeouts and caching are normal. It also means a badly behaved scanner can slow legitimate work, which is why exclusions exist.

### On-demand scanning

On-demand scanning is a manual or scheduled full scan of selected paths or the whole disk. It is not in the critical path, so it can be thorough: deeper unpacking, slower emulation, and more rules.

Typical uses:

- Investigating a device after a suspicious alert.
- Scanning a newly attached drive.
- Running a scheduled weekly baseline scan.
- Verifying that a quarantine or cleanup worked.

The trade-off is time and resource use. A full scan on a large disk can take hours and affect performance, so schedule it outside working hours and tell users what to expect.

| Property | On-access | On-demand |
|---|---|---|
| Trigger | File accessed or executed | Manual or scheduled |
| Position | In the data path | Outside the data path |
| Speed requirement | Very high | Lower |
| Depth | Optimised, cached | Thorough |
| Main value | Prevention | Detection and verification |

---

## Quarantine and remediation

When antivirus finds something, it has several possible responses.

- Clean: remove the malicious portion from an infected file while preserving the original. This works for some viruses and macro infections.
- Quarantine: move the file to a protected area where it cannot execute, keeping a copy for analysis. Quarantine is reversible, which makes it the safest default when a false positive is possible.
- Delete: remove the file. This is destructive and should be reserved for high-confidence detections.
- Block access: prevent the file from running without moving it.

Quarantine is important for two reasons. First, it preserves evidence: an analyst can inspect the original. Second, it supports recovery from false positives: a legitimate file can be restored.

> [!important]+ Quarantine is not the same as remediation
>
> Removing one malicious file does not undo the attacker's other actions. Credentials may have been stolen, persistence may exist elsewhere, and other machines may be affected. Quarantine is one step in an incident, not the end of it. See [[Endpoint-Security-Incident-Response]].

Common mistakes with quarantine include deleting rather than quarantining, never reviewing the quarantine queue, and restoring a file without understanding why it was flagged.

---

## Practical: Microsoft Defender Antivirus on Windows

Assumed OS: Windows 11 23H2 or Windows Server 2022, elevated PowerShell or elevated Command Prompt. All values below are invented lab examples.

### Check protection status

```powershell
Get-MpComputerStatus |
    Select-Object AMProductVersion, AntivirusEnabled, RealTimeProtectionEnabled,
                  OnAccessProtectionEnabled, AntivirusSignatureAge,
                  AntivirusSignatureLastUpdated
```

Purpose: confirm that antivirus is enabled, real-time protection is on, and signatures are fresh. `Get-MpComputerStatus` is the documented Defender health cmdlet. `Select-Object` keeps the relevant fields.

Illustrative output (lab VM):

```text
AMProductVersion            : 4.18.26030.4
AntivirusEnabled            : True
RealTimeProtectionEnabled   : True
OnAccessProtectionEnabled   : True
AntivirusSignatureAge       : 0
AntivirusSignatureLastUpdated : 11/23/2026 08:02:11
```

Interpretation: `AntivirusSignatureAge : 0` means signatures were updated today. `RealTimeProtectionEnabled : True` means on-access scanning is active. If `AMRunningMode` (not shown here) reads `Passive`, another product is the primary antivirus and Defender is not enforcing.

Possible errors: `Access is denied` when not elevated; `The term 'Get-MpComputerStatus' is not recognized` on very old Windows versions. Verification: run the command after a reboot and confirm the same values.

### List threats and detections

```powershell
# Detailed threat records currently known to the engine
Get-MpThreat |
    Select-Object ThreatName, SeverityID, Resources |
    Format-List

# Detection events with time and affected resource
Get-MpThreatDetection |
    Sort-Object InitialDetectionTime -Descending |
    Select-Object -First 5 ThreatID, Resources, InitialDetectionTime
```

Purpose: distinguish a threat record (what the engine identified) from a detection event (when and where it was seen). Both cmdlets are documented by Microsoft. `Sort-Object` and `Select-Object -First 5` limit noise.

Illustrative output (lab VM):

```text
ThreatName   : Trojan:Win32/LabSample!demo
SeverityID   : 4
Resources    : {file:_C:\Users\labuser\Downloads\invoice.doc}
```

Possible errors: an empty result simply means no recorded detections, not no malware. Verification: compare the resource path with the antivirus event log in Event Viewer.

### Run scans with PowerShell

```powershell
# Quick scan of common high-risk locations
Start-MpScan -ScanType QuickScan

# Full scan of all fixed drives
Start-MpScan -ScanType FullScan

# Custom scan of one folder
Start-MpScan -ScanType CustomScan -ScanPath 'C:\Users\labuser\Downloads'
```

Purpose: `Start-MpScan` initiates a scan; the `-ScanType` switch selects quick, full, or custom. `-ScanPath` is required for a custom scan. These cmdlets require elevation. A quick scan is fast and targets likely locations; a full scan takes longer; a custom scan is useful for verifying a specific file or folder.

Security implication: starting a full scan during working hours can affect performance. Warn users and schedule appropriately. Verification: check `FullScanEndTime` and `QuickScanEndTime` with `Get-MpComputerStatus`.

### Use MpCmdRun for scripted scans

`MpCmdRun.exe` is the command-line utility for automation and scheduled tasks. Microsoft documents it as requiring an elevated Command Prompt, and it is not on the default PATH, so navigate to its folder first. Current versions live in `C:\ProgramData\Microsoft\Windows Defender\Platform\<version>` or `C:\Program Files\Windows Defender`.

```dos
:: Navigate to the Defender folder (Command Prompt, elevated)
cd /d "%ProgramFiles%\Windows Defender"

:: Quick scan (scan type 1); full scan is type 2
MpCmdRun.exe -Scan -ScanType 1

:: Custom scan of a single folder (scan type 3 requires -File)
MpCmdRun.exe -Scan -ScanType 3 -File "C:\Users\labuser\Downloads"

:: Update signatures
MpCmdRun.exe -SignatureUpdate

:: List quarantined items
MpCmdRun.exe -Restore -ListAll

:: Restore a quarantined item by its recorded path
MpCmdRun.exe -Restore -FilePath "C:\Users\labuser\Downloads\invoice.doc"

:: Check whether a file is excluded from scanning
MpCmdRun.exe -CheckExclusion -Path "C:\Users\labuser\Downloads\invoice.doc"

:: Check connectivity to the cloud protection service
MpCmdRun.exe -ValidateMapsConnection
```

Flag explanations:

- `-Scan` starts a scan. With no options it runs a quick scan on most configurations; `-ScanType` makes the choice explicit. Documented values are `0` (device default), `1` (quick), `2` (full), and `3` (custom).
- `-File` supplies the file or folder for a custom scan and is valid only with `-ScanType 3`.
- `-SignatureUpdate` checks for new security intelligence updates.
- `-Restore -ListAll` lists all quarantined items. `-Restore -FilePath` restores one item by its original path. Restoring is dangerous if the file is genuinely malicious; verify first.
- `-CheckExclusion` reports whether a path is excluded from scanning, a common cause of "why did AV miss this?".
- `-ValidateMapsConnection` tests communication with Microsoft's cloud protection service.

Return codes for `-Scan` are documented as `0` (no malware found, or malware found and remediated) and `2` (malware found but not remediated, user action required, or scanning errors). Do not treat `2` as a minor detail; investigate it.

Common errors documented by Microsoft include `0x800106BA` when the Defender service is disabled, and "MpCmdRun is not recognized" when running from the wrong directory. Verification after any of these commands: check the event log or re-run `Get-MpThreatDetection`.

> [!warning]+ Restore only what you have verified
>
> `MpCmdRun.exe -Restore` puts a quarantined file back. Restoring a real malicious file undoes the protection. Only restore after confirming the detection was a false positive, and preferably in an isolated lab.

---

## Practical: ClamAV on Linux

ClamAV is an open-source antivirus engine used mainly on Linux for scanning files, mail gateways, and servers. Assumed OS: Ubuntu 24.04 LTS. Install with `sudo apt install clamav clamav-daemon` and update the database with `sudo freshclam` before scanning.

```bash
# Update the signature database (requires root)
sudo freshclam

# Scan the current directory non-recursively, reporting only infected files
clamscan --infected .

# Scan recursively with a log file and quiet output
clamscan --recursive --infected --log=/tmp/lab-clamscan.log /home/labuser

# Move infected files to a quarantine folder instead of deleting them
mkdir -p /tmp/lab-quarantine
clamscan --recursive --infected --move=/tmp/lab-quarantine /home/labuser/Downloads

# Check the engine and signature version
clamscan --version
```

Purpose and flags:

- `freshclam` downloads the latest virus database; it needs write access to the signature directory, hence `sudo`.
- `clamscan` is the one-time scanning tool and loads the database on each run; it does not need a running daemon.
- `--recursive` descends into subdirectories. Without it, only the given directory's immediate files are scanned.
- `--infected` prints only infected files, which keeps output manageable.
- `--log=FILE` writes a full report to a file.
- `--move=DIRECTORY` moves detected files into a quarantine directory. The ClamAV documentation warns that `--remove` is generally a bad idea because false positives happen; `--move` is the safer choice.
- `--version` prints the engine and signature database versions.

Illustrative output (lab VM):

```text
/home/labuser/Downloads/lab-test.txt: OK
----------- SCAN SUMMARY -----------
Known viruses: 8700000
Scanned directories: 3
Scanned files: 12
Infected files: 0
```

Possible errors:

- `LibClamAV Error: cli_loaddbdir(): No supported database files found` means signatures were never downloaded; run `sudo freshclam` first.
- `Permission denied` on a directory means the scanning user cannot read it; use `sudo` where appropriate, but understand the risk of scanning as root.
- `Unknown option` means the installed ClamAV version differs; check `clamscan --help`.

Security implication: ClamAV is a detection toolkit, not a full endpoint suite. Its own documentation states it has no quick-scan mode and that a full system scan takes a long time. Verification: confirm the summary line shows the expected number of files and that the log file was created.

---

## Limitations of antivirus: stated plainly

This section is deliberately unambiguous. Antivirus is useful, but the following limits are real.

1. It is strongest against known threats. A brand-new, never-seen malicious file may pass until a signature or rule exists.
2. It does not reliably stop fileless attacks. If malicious behaviour lives in memory or uses existing administrative tools, there may be no file to scan.
3. It cannot fully protect against stolen credentials. An attacker signing in with valid credentials may look like the user.
4. Signatures and heuristics produce false positives. Legitimate files can be flagged, which is why quarantine is preferable to deletion.
5. It can be evaded. Attackers pack, obfuscate, encrypt, and test their samples against antivirus products before deploying them.
6. It can be disabled. A local administrator may stop the service, add exclusions, or tamper with the agent; central monitoring is needed.
7. On-access scanning has performance limits. Deep inspection on every file open is too slow, so shortcuts are taken.
8. It does not undo a compromise. Cleaning a file does not remove persistence, rotate stolen passwords, or recover encrypted data.
9. Scanning is not the same as investigation. An alert is a starting point, not a conclusion.

For these reasons, modern endpoint security layers antivirus with EDR, host firewalls, application control, and good logging. See [[Anti-Malware]] and [[Endpoint-Detection-and-Response]].

---

## Advanced considerations

- Cloud-delivered protection can shorten the window between a new threat appearing and a verdict being available, but it requires connectivity and raises privacy questions about what is submitted.
- Exclusion management is a governance problem. Every exclusion is a deliberate blind spot; require justification, owner, and review date. Use `MpCmdRun.exe -CheckExclusion` to verify.
- Performance testing before rollout should include full scans, build tasks, and archive-heavy workloads, because developers and data scientists often hit the worst cases.
- Retention of quarantine and detection history matters for incidentresponse; short retention can erase evidence before an investigation begins.
- Antivirus on servers needs different tuning from desktops: frequent large file operations make aggressive on-access scanning expensive, and many server workloads are better protected by application control and narrow egress rules.

---

## Where to go next

Read [[Anti-Malware]] for the broader engine ecosystem, [[Signature-Based-Detection]] and [[Heuristic-Detection]] for the mechanisms in depth, and [[Microsoft-Defender-Antivirus]] for platform specifics. The thin line between antivirus and EDR is the subject of [[Endpoint-Detection-and-Response]].

---

## References

- [Microsoft Learn: Use the command line to manage Microsoft Defender Antivirus (MpCmdRun)](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus) — Microsoft, updated 2026. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpThreatDetection](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpthreatdetection) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Start-MpScan](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan) — Microsoft, current. Accessed 2026-11-23.
- [ClamAV Documentation: Scanning](https://docs.clamav.net/manual/Usage/Scanning.html) — ClamAV team, current. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
