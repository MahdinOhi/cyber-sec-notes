---
title: Backup Security
aliases:
  - Secure Backups
  - 3-2-1 Backup Rule
  - Ransomware Recovery Planning
tags:
  - system-security
  - hardening
  - backup
  - recovery
  - ransomware
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Backup Security

> [!info]+ Key idea
>
> A backup is only useful if it can restore the right data when it is needed and cannot be destroyed by the same event that destroyed the original. The 3-2-1 rule, encryption, immutability, and regular restore testing turn a copy of data into a dependable recovery control, especially against ransomware that actively seeks and deletes backups.

## Why backups are a security control

Backups are usually discussed under availability, but they are also a recovery control in the sense of [[Preventive-Detective-Corrective-and-Recovery-Controls]] from Module 1. When ransomware encrypts files, when an administrator deletes a configuration by mistake, when a disk fails, or when a bad update corrupts a database, the backup is the last line of defence.

A hardened host can still be lost. [[Disk-Encryption]] protects data if a disk is stolen, and [[Firewall-Configuration]] reduces exposure, but neither restores a deleted file. The learning plan's final assessment requires a restore test precisely because an untested backup is an assumption rather than evidence.

This note covers the principles and security properties of backups. The mechanics of running backup software belong to the operations side of the series; the decisions belong in the baseline.

## The 3-2-1 rule

The 3-2-1 rule is a widely used design guideline:

- Keep at least three copies of data: the production copy plus two backups.
- Store them on two different types of media or storage systems, so a failure affecting one technology does not take out both.
- Keep at least one copy offsite, meaning in a different physical location or a logically separate environment.

An example for a lab: data on the VM's virtual disk, a nightly copy on a separate NAS in the same host, and a weekly encrypted copy in a separate cloud or offline drive. Each layer fails for different reasons. Modern variants add requirements for immutability and offline copies because ransomware changed the threat model.

> [!note+] Offsite does not mean reachable
>
> A cloud-synced folder that an attacker can delete from the host is not an offsite backup; it is a remote copy of the same writable state. True separation means the backup system has different credentials and the host cannot delete the stored copies.

## Threats to backups

Ransomware operators know that backups defeat their business model, so they target them deliberately:

- They look for backup shares and credentials on the compromised host and delete or encrypt the copies.
- They wait before encrypting, so recent backups also contain the attacker's foothold or the encryption has already spread before the next cycle.
- They abuse legitimate backup software or administrative tools to avoid detection.
- They delete Volume Shadow Copies on Windows, which are local snapshots, using built-in commands.

Other threats include accidental deletion, hardware failure, fire or flood, theft, and corruption that is only discovered during restore. A backup strategy must address all of these, not only malware.

## Core properties of a trustworthy backup

### Encryption

Backups contain the same sensitive data as the original, so they must be encrypted both in transit and at rest. Use strong, standard encryption with keys held separately from the backup storage. If the backup service can decrypt data with a key it stores alongside the data, an attacker who compromises the service may obtain everything.

Linux backup tools commonly integrate GPG or use an encrypted destination; Windows backup tools may use BitLocker on the target volume or built-in encryption. The encryption concepts are covered in [[Disk-Encryption]]; the key-management policy belongs to Module 3's [[Secrets-Management]].

### Immutability

An immutable backup cannot be modified or deleted for a defined retention period, even by an account with administrative rights. Implementations include object-lock features in cloud storage, write-once media, and backup appliances with retention locking.

Immutability is the single most effective anti-ransomware backup property, because it removes the attacker's ability to destroy recovery points. It must be configured with care: a retention lock that cannot be released will keep storage in use until it expires, so test with short periods first and document the break-glass procedure for the storage administrator.

### Versioning and retention

Keep multiple restore points, not just the latest copy. If ransomware encrypts data over several days, the newest backups contain encrypted files. A retention policy with daily, weekly, and monthly points lets the responder choose a clean one. Retention length is driven by business needs, legal requirements, and detection time: if an intrusion typically goes unnoticed for weeks, a two-week retention is insufficient.

### Access separation

Backup infrastructure should use credentials that are not available on the hosts being backed up. A common design is a dedicated backup account with access only to the backup target, stored in a credential vault and never reused for daily administration. On Windows, restricting who can delete snapshots and who can change backup policy reduces the blast radius of a compromised administrator account; see [[Privilege-Reduction]].

### Offline or isolated copies

A copy that is physically disconnected or logically isolated from the production network cannot be reached by ransomware spreading through that network. Offline media must be rotated and tested, which adds operational effort but provides strong assurance.

## Testing restores

A backup that has never been restored is not verified. Testing should include:

1. A scheduled, automated integrity check that verifies the backup data can be read and that checksums match.
2. A periodic full restore of a representative system into an isolated lab that uses the same `192.168.56.0/24` range from the series' examples.
3. A test of the specific scenario most likely to occur: a single file, a database, and a whole host.
4. A timed exercise that measures how long restoration takes, because recovery time objectives are meaningless without a measurement.
5. A record of the result, the date, the operator, and any problems, saved as evidence in the change or audit record.

> [!warning]+ Restore tests can disrupt isolated labs
>
> Restoring a backup into the wrong environment can overwrite a working machine or introduce malware into a clean network. Use a dedicated isolated lab, never restore over a production host during a test, and scan restored data before connecting it to any shared network.

The restore test is also where key management is proven. If the encryption key or recovery key cannot be located quickly, the backup has failed even though the data is intact.

## Ransomware recovery scenario

A realistic sequence shows why the properties above matter:

1. An attacker gains access through a phished credential or an exposed service and spends days exploring.
2. They obtain an account that can reach the backup target and begin deleting recent copies and shadow copies.
3. They encrypt production data and leave a ransom note.
4. The responder isolates affected hosts, preserving logs from [[Logging-and-Auditing]] for investigation.
5. Because the backup had immutable, offsite copies with separate credentials, clean restore points survive.
6. The responder selects a restore point from before the initial foothold, rebuilds hosts from known-good images, restores data, and rotates all credentials.
7. After recovery, the vulnerability that allowed entry is fixed through the patch or hardening process, and the incident is reviewed.

If any of steps 2 or 5 fails, the organisation faces a much harder decision. Note that restoring data alone is not enough: if the original weakness remains, the host will be compromised again.

## Relationship to other controls

Backup security connects to several other notes:

- [[Disk-Encryption]] protects data at rest; backups extend that protection to copies and must use their own keys.
- [[Configuration-Drift]] and [[System-Hardening-Automation]] make rebuilt hosts conform to the baseline instead of restoring old weaknesses.
- [[Security-Baseline-Validation]] provides evidence that a restored host is still compliant.
- [[Logging-and-Auditing]] supplies the timeline used to choose a clean restore point.
- [[Time-Synchronization]] makes those timelines trustworthy.
- [[Patch-Lifecycle]] fixes the vulnerability that allowed the incident.
- Module 4's [[Emergency-Patching]] and Module 6's [[Ransomware-Protection]] develop related response topics.

## Security analysis and trade-offs

More copies and longer retention cost storage money and increase the surface for key management. Immutability can delay legitimate deletions. Offline media requires manual work. The right balance comes from a risk assessment: how much data can be lost, how quickly must systems return, and how long might an attacker remain undetected.

Common mistakes:

- Treating replication as a backup, so a deletion is replicated instantly.
- Keeping backup credentials on the hosts being protected.
- Never testing a restore, or testing only a single small file.
- Retaining too few versions to recover from a slow-moving attack.
- Storing encryption keys with the backup data.
- Assuming cloud sync provides immutability.
- Forgetting to include configuration, identities, and encryption keys in the backup scope, not just user files.

## Verification checklist for a baseline

1. Confirm the 3-2-1 layout is documented and implemented.
2. Confirm encryption at rest and in transit, with keys stored separately.
3. Confirm at least one copy is immutable or offline.
4. Confirm retention covers the expected detection window.
5. Confirm backup credentials are separate from production administration.
6. Review the most recent restore-test result and remediate any failure.
7. Record the evidence in the validation report described in [[Security-Baseline-Validation]].

## What belongs in the backup scope

A backup plan that covers only user documents will fail during a real recovery. The scope should be derived from the host's role and the build process, not from whatever is easiest to copy. Typical items include:

- Operating-system configuration and the baseline definition, so a rebuilt host does not return with the original weaknesses. [[System-Hardening-Automation]] explains how configuration is stored as code.
- Identity data and local accounts, including group memberships and the mapping of service accounts. Rebuilt hosts with different local SIDs or UIDs can lose access to restored files.
- Encryption keys and recovery material, stored separately from the encrypted data. Without them, restored volumes remain unreadable.
- Application data and databases, using a method that produces a consistent point-in-time copy rather than copying live files that are mid-write.
- Logs and audit records needed to investigate the incident that made the restore necessary; see [[Logging-and-Auditing]].
- Boot configuration and firmware settings where the role depends on them, as discussed in [[BIOS-and-UEFI-Security]].

Databases deserve special care: a file copy of a running database may be internally inconsistent. Use the database's own backup facility or a snapshot mechanism designed for it, and verify the copy by restoring it into a lab instance.

> [!note+] Retention of old keys
>
> If an encryption key is rotated, older backups may depend on the previous key. Keep retired keys for as long as any backup encrypted with them must remain restorable, and record which key belongs to which backup generation.

## Summary

Backup security makes recovery dependable despite failures and deliberate attacks. Apply the 3-2-1 rule, encrypt copies with separately held keys, make at least one copy immutable or offline, keep multiple restore points, separate backup credentials, and test restores regularly including full host recovery. Ransomware defence depends on these properties because attackers actively destroy backups before encrypting data.

## References

- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://doi.org/10.6028/NIST.SP.800-34r1) — NIST, 2010. Accessed 2026-11-23.
- [NIST SP 800-184: Guide for Cybersecurity Event Recovery](https://doi.org/10.6028/NIST.SP.800-184) — NIST, 2016. Accessed 2026-11-23.
- [CISA: Ransomware Guidance and Resources](https://www.cisa.gov/ransomware) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://doi.org/10.6028/NIST.SP.800-88r1) — NIST, 2014. Accessed 2026-11-23.
- [Microsoft: Backup and recovery overview](https://learn.microsoft.com/en-us/windows-server/storage/windows-server-backup/overview) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, 2024. Accessed 2026-11-23.
