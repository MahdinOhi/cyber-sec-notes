---
title: Ransomware Protection
aliases:
  - Ransomware Defense
  - Anti-Ransomware
tags:
  - system-security
  - endpoint-security
  - ransomware
  - incident-response
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Ransomware Protection

> [!info]+ Key idea
>
> Ransomware is an endpoint problem with a business consequence. Defence is layered: stop delivery, detect the unusual behaviour of encryption early, limit the blast radius with least privilege and application control, and make recovery inevitable with tested, offline, immutable backups. No single product makes ransomware harmless.

## What ransomware is and how it works

Ransomware is malware that denies access to data or systems and demands payment for restoration. Two main forms exist. Crypto-ransomware encrypts files so they cannot be read; locker-ransomware locks the user interface or device without necessarily encrypting data. Many modern families do both and add double extortion: they steal data first and threaten to publish it if the ransom is not paid. That makes backup alone insufficient — recovery restores availability, not confidentiality.

The attack usually proceeds in stages:

1. Access: phishing, a stolen credential, exploitation of a vulnerable service, or a compromised supply chain component.
2. Establishment: persistence and defence evasion, including disabling security tools and deleting shadow copies. See [[Persistence-Detection]].
3. Discovery and lateral movement: enumerating shares, domains, and backup systems; moving to other hosts.
4. Exfiltration: copying valuable data to attacker-controlled storage.
5. Encryption: walking the filesystem and encrypting documents, databases, and sometimes boot records.
6. Extortion: dropping a ransom note and presenting a payment demand.

The earlier you detect, the cheaper the incident. By stage 5, data is already being lost.

> [!warning]+ Authorised labs only
>
> Never run ransomware, a ransomware simulator, or a file-encryption test on a system you do not own and have explicit permission to test. Use an isolated VM with a snapshot, a host-only network, and dummy data. The commands below are defensive checks and harmless test files only.

## The encryption process and why it is observable

Modern ransomware is fast and deliberate. It often uses a hybrid scheme: a symmetric file key (for example AES) encrypts each file quickly, and an asymmetric key (for example RSA) encrypts the file key so the victim cannot recover it without the attacker's private key. Many families only encrypt part of each file (intermittent encryption) to save time while still destroying usability.

Encryption produces observable side effects:

- A process opens many files it has never touched before, reads them, and rewrites them with different content.
- File names and extensions change in bulk; ransom notes appear in many directories.
- Volume shadow copies (Windows point-in-time snapshots) are deleted, and recovery is disabled.
- The ransom note and new file extensions are written by the same process that is touching the documents.
- CPU and disk activity spike on affected hosts.
- A canary file (a harmless decoy file placed where an attacker is likely to encrypt it) changes or disappears.

No single signal is conclusive. A legitimate backup, indexing, or migration tool also opens many files. The strongest detections combine file-volume anomalies with context: an unsigned or rare process, a service account used on a workstation, and concurrent deletion of recovery data.

```mermaid
flowchart TD
    A["Initial access<br/>phish, stolen credentials, exploit"] --> B["Establish persistence<br/>disable defences"]
    B --> C["Discover and move laterally"]
    C --> D["Exfiltrate data"]
    C --> E["Prepare: delete shadow copies, stop backup agents"]
    E --> F["Mass file encryption"]
    D --> F
    F --> G["Ransom note and demand"]
    F --> H["Detection points"]
    H --> H1["Canary file changed"]
    H --> H2["Mass rename or write rate"]
    H --> H3["Unusual process touching many files"]
    H --> H4["Recovery deletion"]
```

The detection points on the right are where endpoint telemetry earns its keep. [[Behavioral-Detection]] explains how such sequences become rules; [[Endpoint-Telemetry]] explains the file and process events required.

## Early detection signals

| Signal | Why it matters | Caveat |
|---|---|---|
| Many files renamed or written in seconds | Core encryption behaviour | Backups, indexing, and scans do this too |
| New extension or ransom note in multiple folders | High confidence | Some families skip the note until the end |
| Deletion of shadow copies or recovery configuration | Preparation for impact | Administrators may do this legitimately during maintenance |
| Rare or unsigned process writing to user documents | Context that upgrades the alert | Legitimate migration tools are unsigned too |
| Canary file changed | Very high confidence, low volume | Only works where canaries are deployed |
| Unusual account authenticating to many hosts | Lateral movement before encryption | Requires cross-host correlation (see [[Endpoint-Monitoring]]) |

## Canary files

A canary file is a decoy document placed in locations an attacker is likely to encrypt: user document folders, shared drives, and database export directories. It contains harmless dummy content and is monitored for change. Because no legitimate user should modify it, a change is a strong, low-noise signal.

Effective canary design:

- Use realistic names and plausible content so the file is treated as a target, for example `Quarterly_Report_Lab.docx` with dummy text.
- Place several in each protected share, not one central file.
- Name them so they sort early alphabetically, since some ransomware walks files in order.
- Monitor by hash and by modification time, and alert on any change.
- Keep the canary read-only for normal users but writable by the monitoring process where the platform allows it, or simply treat any change as an alert.
- Store the expected hash outside the monitored share so the attacker cannot rewrite both.

Canaries are a detection control, not a prevention control. They work best when paired with an automated response that isolates the host (see [[Endpoint-Security-Incident-Response]]).

## Backup strategy: the control that actually decides the outcome

If detection fails, backup quality determines whether the organisation recovers. Three properties matter more than brand:

- The 3-2-1 rule: at least three copies of data, on two different media types, with one copy off-site.
- Immutability and offline copies: at least one copy cannot be deleted or overwritten by compromised credentials, for example an object-lock repository or a detached tape. Attackers deliberately target backups.
- Tested restores: a backup that has never been restored is an assumption, not a control. Schedule restore drills and record the results.

Other important practices: versioned backups (so you can restore a point before the encryption began), protection of backup infrastructure accounts with strong authentication and separate privileges, monitoring for deletion of backup jobs, and documenting recovery time objectives (RTO, how quickly systems must return) and recovery point objectives (RPO, how much data loss is acceptable).

> [!important]+ Backup and encryption notes
>
> This section covers backup as a ransomware recovery control. The general design of backup security and encryption is covered in Module 2's [[Backup-Security]] and [[Disk-Encryption]]; the endpoint deployment and key-escrow aspects are in [[Endpoint-Disk-Encryption]] in this module. Consult those for the underlying mechanics rather than repeating them here.

## Endpoint controls that limit impact

- Application control: allow only approved executables to run, which blocks many first-stage payloads. See [[Application-Control]].
- Attack Surface Reduction rules: Microsoft Defender ASR rules can block common ransomware behaviours such as Office processes creating child processes or executable content running from email and webmail folders. See [[Microsoft-Defender-Antivirus]] and [[Windows-Defender-Architecture]].
- Controlled folder access: Defender feature that blocks untrusted applications from writing to protected folders.
- Least privilege: remove local administrator rights from ordinary users so ransomware cannot install services or disable agents easily. See [[Principle-of-Least-Privilege]] in Module 1.
- Network segmentation: prevents a single infected host from reaching every share. This belongs to `03-Network-Security/` and is described in words here rather than linked.
- EDR isolation and rollback: modern EDR can isolate a host from the network and, where supported, roll back file changes made by a malicious process. Rollback is useful for a small number of files on one host; it is not a substitute for backups in a large encryption event.

## Practical defensive checks

### Windows: verify controlled folder access and recovery points

```powershell
# Requires: elevated PowerShell, Windows 11 23H2 / Server 2022
# Purpose: check Defender controlled folder access and shadow copies
Get-MpPreference |
  Select-Object EnableControlledFolderAccess, ControlledFolderAccessProtectedFolders |
  Format-List

# List existing shadow copies (Volume Shadow Copy Service)
vssadmin list shadows
```

`Get-MpPreference` shows the current setting; `Enabled` means controlled folder access is active. `ControlledFolderAccessProtectedFolders` lists extra folders beyond the defaults. The second command queries VSS snapshots, which can be used to restore files if ransomware did not delete them.

Expected output (illustrative):

```text
EnableControlledFolderAccess        : Enabled
ControlledFolderAccessProtectedFolders : {C:\Lab\ProtectedShare}

vssadmin 1.1 - Volume Shadow Copy Service administrative command-line tool
(c) Copyright Microsoft Corp.

Contents of shadow copy set ID: {abc...}
   Contained 1 shadow copies at creation time: 11/23/2026 08:00:00
   Shadow Copy ID: {def...}
   Original Volume: (C:)\\?\Volume{...}\
```

Common errors: `vssadmin` requires elevation and reports "Error: Invalid syntax" or access denied otherwise; if no shadow copies exist, System Protection may be disabled or the copies were deleted. Verify with `Get-ComputerRestorePoint` where supported. To enable the feature in a lab, use `Set-MpPreference -EnableControlledFolderAccess Enabled`, then confirm with the same `Get-MpPreference` command. Reverse with `Disabled`. Do this only in a lab first because it can block legitimate applications; use `AuditMode` to observe without blocking.

### Windows: verify a canary file by hash

```powershell
# Requires: read access to the lab share; dummy canary data only
$canary  = 'C:\Lab\ProtectedShare\Quarterly_Report_Lab.docx'
$baseline = '0000000000000000000000000000000000000000000000000000000000000000'
$now = (Get-FileHash -Path $canary -Algorithm SHA256).Hash
if ($now -eq $baseline) { 'Canary unchanged' } else { 'ALERT: canary changed - investigate' }
```

`Get-FileHash` computes SHA-256; the baseline is a dummy all-zero placeholder that you would replace with the value recorded when the canary was created. A changed hash is the alert. Store the baseline outside the protected share, or an attacker able to modify the share could rewrite it. If the file is missing, `Get-FileHash` throws an error — treat that as an alert too by using `-ErrorAction Stop` inside a `try`/`catch` in a production monitor.

### Linux: check backup integrity and canary hashes

```bash
# Requires: tar and sha256sum on Ubuntu 24.04; lab data only
# Purpose: create a canary baseline and verify it later
CANARY=/srv/labshare/quarterly_report_lab.txt
sha256sum "$CANARY" > /root/lab_canary.sha256     # record baseline outside share
sha256sum --check /root/lab_canary.sha256         # verify: expect "OK"
```

`sha256sum` writes a hash-and-path line; redirecting to a file outside the share stores the baseline. `sha256sum --check` re-hashes the named file and reports `OK` or `FAILED`, and reports a missing file as a failure. In monitoring, a `FAILED` result should raise an alert. For real backups, use a tool with versioning and immutable storage; a plain `tar` archive is useful for learning but is not an anti-ransomware backup by itself.

## Recovery and lessons learned

When encryption is detected:

1. Isolate affected hosts immediately (network isolation, not just shutdown, to preserve volatile evidence).
2. Do not reboot before volatile data is captured if forensics will be performed.
3. Identify patient zero and the account used; check for persistence and lateral movement on every reachable host.
4. Eradicate the root cause: remove malware, rotate credentials, patch the exploited vulnerability.
5. Restore from a known-clean backup into a clean environment, and scan restored data before reconnecting.
6. Verify that restores worked, then monitor closely for reinfection.

Afterwards, update detections with the new indicators and techniques, review why the early signals were missed, and test the restore procedure again. NIST SP 800-61 Rev. 2 describes this as the post-incident activity phase; the full workflow is in [[Endpoint-Security-Incident-Response]]. Paying the ransom is a business and legal decision with no guarantee of recovery and is outside the scope of this technical note.

## Summary

Ransomware defence is a chain: reduce access, detect the preparation and encryption behaviour early, limit what a compromised host can reach, and keep tested immutable backups. Canary files give a low-noise early signal; EDR isolation and rollback help at small scale; backups decide the outcome at large scale. Expect attackers to target your recovery path, and practise the restore before you need it.

## References

- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CISA Stop Ransomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Ransomware guidance and best practices](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/ransomware-protection/) — Microsoft Learn, current. Accessed 2026-11-23.
- [Use controlled folder access](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders) — Microsoft Learn, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Impact – Data Encrypted for Impact (T1486)](https://attack.mitre.org/techniques/T1486/) — MITRE, current. Accessed 2026-11-23.
- [CIS Controls v8](https://www.cisecurity.org/controls/v8/) — Center for Internet Security, 2021. Accessed 2026-11-23.
