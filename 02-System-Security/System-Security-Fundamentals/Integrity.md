---
title: Integrity
aliases:
  - Data Integrity
  - System Integrity
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Integrity

> [!info]+ Key idea
>
> Integrity means data and systems are accurate, complete, and changed only by authorised actions. Confidentiality asks "who can read?"; integrity asks "has anything been altered, by whom, and can we prove it?"

## Definition and two faces

Integrity is the property that information has not been altered in an unauthorised way, and that a system behaves as its designers intended. It covers accuracy, completeness, consistency, and authenticity of origin.

It is useful to separate two faces. Data integrity concerns the content: a record, file, or message is correct and whole. System integrity concerns the machine: the kernel, binaries, libraries, and configuration are the expected versions and have not been tampered with. An attacker who changes a file's contents violates data integrity; an attacker who replaces a system library violates system integrity — and can then falsify the evidence that would have revealed the first attack.

This distinction explains why integrity is foundational. [[Confidentiality]] can be defeated by a compromised kernel, and [[Availability]] can be defeated by a corrupted boot loader. Integrity is the property that lets you trust the tools you use to check everything else.

## Why integrity fails

Unauthorised change happens through several routes.

- Human error: a typo in a configuration file, an incorrect deployment, or a mistaken delete. These are the most common integrity failures in practice.
- Malicious modification: an attacker edits a file, plants a backdoor, or alters a log to hide their activity.
- Malware and ransomware: code that encrypts or overwrites files deliberately.
- Corruption: hardware faults, power loss, or bugs that damage data without any adversary.
- Supply-chain changes: a compromised update or dependency that arrives through a trusted channel.

A good integrity design treats all of these as the same problem: detect unintended change, prevent it where possible, and recover when it happens.

## Mechanisms

### Hashing

A cryptographic hash function maps data of any size to a fixed-length value, called a digest or hash. It has three relevant properties: it is deterministic (the same input always gives the same digest), it is sensitive (a tiny input change produces a completely different digest), and it is one-way in practice (you cannot reconstruct the input from the digest).

Hashing detects accidental or deliberate changes when you have a trusted copy of the digest to compare against. On Linux:

```bash
# Example output on Ubuntu 24.04 (illustrative)
sha256sum /etc/ssh/sshd_config
# 3f9a1c7d5e0b4a2f...9d41c  /etc/ssh/sshd_config
```

The `sha256sum` command computes a SHA-256 digest. To verify, save the digest when the system is known-good, then recompute and compare. On Windows the equivalent is:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-FileHash -Algorithm SHA256 C:\Windows\System32\notepad.exe
# Algorithm       Hash                                                   Path
# ---------       ----                                                   ----
# SHA256          A1B2C3D4E5F6...  C:\Windows\System32\notepad.exe
```

`Get-FileHash` is a built-in PowerShell cmdlet; `-Algorithm` selects the hash function. Both commands are read-only.

The critical limitation: a hash stored on the same writable disk as the file proves nothing against an attacker who can modify both. To be meaningful, the reference digest must be protected — stored read-only, on a different machine, or signed.

Package managers apply this idea at scale. `debsums -c` on Debian/Ubuntu checks installed files against the digests shipped in packages, and `rpm -Va` on RHEL-family systems verifies package files. These commands report changed files, which may be legitimate local configuration or a sign of tampering.

### Digital signatures

A digital signature combines a hash with public-key cryptography. The signer computes a digest of the data and encrypts it with a private key; anyone with the corresponding public key can verify both that the digest matches and that it was produced by the private key holder. This provides integrity and authenticity together — see [[Authenticity]] and [[Non-Repudiation]].

Signatures solve the "where do I store the trusted digest?" problem. The public key or certificate is distributed through a separate trusted channel, and the signature travels with the data. Operating systems use this for package signing, Secure Boot, and driver signing. Module 3 continues with [[Certificate-Management]].

### Transaction controls

A transaction is a sequence of operations treated as one unit. Database systems guarantee ACID properties: atomicity (all operations happen or none do), consistency (data remains valid), isolation (concurrent transactions do not interfere), and durability (committed changes survive failure).

A simple example illustrates why this is an integrity control. Transferring money between accounts involves two updates: debit one, credit the other. If the system crashes between them, money disappears. A transaction makes both updates succeed or both roll back.

```sql
-- Example transaction on a lab database (PostgreSQL syntax)
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1001;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2002;
COMMIT;
```

`BEGIN` starts the transaction, the two `UPDATE` statements change balances, and `COMMIT` makes them permanent together. If either statement fails, `ROLLBACK` would undo both. Without the transaction wrapper, a partial change violates integrity even with no attacker involved.

Beyond databases, integrity controls include write-once storage, append-only logs, version control with signed commits, and audit records that are sent immediately to a separate collector so a compromised host cannot edit them.

### System integrity mechanisms

Secure Boot verifies signatures of boot components before running them, stopping unsigned bootkits. Measured boot records hashes of components in the TPM (Trusted Platform Module, a dedicated security chip), allowing a remote party to check the boot state — a process called attestation. File integrity monitoring tools watch critical files for changes. Operating systems protect their own files with permissions and, in some cases, immutable flags or mandatory access control.

At the application level, code signing verifies that a binary came from a trusted publisher and was not modified. At the data level, backups provide recovery when integrity is lost. All of these are explored further in Module 2's [[Secure-Boot-Fundamentals]] and [[Backup-Security]].

## Attacks against integrity

### Unauthorised modification

The direct attack: an attacker edits a record, changes a configuration, or plants code. Examples include altering a payment amount, adding a new line to an SSH authorized_keys file, or replacing a system binary with a backdoored one.

### Tampering with evidence

Attackers commonly modify logs and timestamps to hide their presence. This is why logs should be shipped to an independent collector promptly: a local log file on a compromised host is not trustworthy evidence.

### Replay and downgrade attacks

A replay attack resends a legitimate old message, such as an authentication token or a signed update. The bytes are authentic, but they are being used at the wrong time. Defences include timestamps, sequence numbers, and nonces (numbers used once). A downgrade attack forces a system to use an older, weaker protocol version whose integrity protections are defective.

### Malleability and unsigned encryption

As noted in [[Security-Objectives-CIA-Triad]], encryption without integrity protection can allow an attacker to modify plaintext in predictable ways by altering ciphertext. Secure designs combine encryption with a message authentication code or use authenticated encryption modes.

### TOCTOU

A time-of-check to time-of-use (TOCTOU) flaw occurs when a system checks a property and then uses the object after an attacker changed it between the two steps. For example, a program checks that a path is a safe file, then opens it — but an attacker swaps the path for a symbolic link in between. The check was correct; the use was not. [[Complete-Mediation]] examines this problem in detail.

> [!warning]+ Integrity failure changes the meaning of every other check
>
> If an attacker can modify the code that verifies integrity, verification results are worthless. Protect the verifier before trusting its output.

## Detection and verification

A practical integrity check combines several layers:

- Compare file hashes against a known-good baseline, stored elsewhere.
- Use package manager verification to find changed system files.
- Review audit logs for writes to sensitive paths.
- Monitor for unexpected new executables, scheduled tasks, or login mechanisms.
- Watch for signing anomalies: unsigned binaries in protected directories or certificates that changed unexpectedly.

The following Bash script creates a simple baseline for a directory and checks it later. It is a learning example, not a production file-integrity system.

```bash
#!/usr/bin/env bash
# Lab-only integrity baseline helper. Run inside an isolated VM.
set -euo pipefail

TARGET="/etc/ssh"
BASELINE="/root/ssh_baseline.sha256"

case "${1:-}" in
  create)
    # Record digest and filename for each regular file in the target.
    find "$TARGET" -type f -print0 \
      | sort -z \
      | xargs -0 sha256sum > "$BASELINE"
    echo "Baseline written to $BASELINE"
    ;;
  check)
    # --check compares recorded digests with current files.
    sha256sum --check "$BASELINE"
    ;;
  *)
    echo "Usage: $0 {create|check}" >&2
    exit 2
    ;;
esac
```

How it works: `find ... -print0` emits filenames separated by null bytes so spaces are handled safely; `sort -z` sorts them; `xargs -0 sha256sum` computes digests; `create` writes them to a file; `check` recomputes and reports mismatches. `set -euo pipefail` makes the script stop on errors and fail on unset variables.

Its limitation is deliberate and instructive: the baseline file lives on the same machine. An attacker with root can rewrite both the changed file and the baseline. Production file-integrity systems store baselines off-host or sign them. This is a concrete example of why [[Defense-in-Depth]] and independent evidence matter.

## Mitigation summary

1. Protect the boot chain and system files with Secure Boot and package verification.
2. Use signatures and trusted key distribution for software and important data.
3. Apply transaction controls and validation to data changes.
4. Keep logs append-only and off-host.
5. Restrict write access with least privilege and separation of duties.
6. Maintain tested backups for recovery.
7. Verify continuously rather than once at installation.

## Advanced considerations

Cryptographic integrity depends on the hash function remaining collision-resistant. Older functions such as MD5 and SHA-1 are deprecated because practical collision attacks exist; use SHA-256 or SHA-3 family functions. Note that the hash used for a digital signature and the hash used for a password store are different problems with different requirements — password hashing needs to be deliberately slow and salted, and is covered in [[Password-Policies]].

In distributed systems, integrity often relies on consensus: multiple nodes must agree on a value before it is committed. This trades availability for integrity, a tension introduced in [[Security-Objectives-CIA-Triad]].

Finally, integrity is a chain. A signed package verified by a compromised package manager, or a log shipped from a compromised host, gives false assurance. Each link must be independently trustworthy.

## Summary

Integrity ensures data and systems are correct and changed only by authorised actions. Hashing detects change, signatures prove origin, transactions prevent partial updates, and secure boot plus file monitoring protect the system layer. Every mechanism depends on a trusted reference stored outside the attacker's reach, which is why integrity work always leads back to trust boundaries and independent evidence.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [FIPS 180-4: Secure Hash Standard (SHS)](https://doi.org/10.6028/NIST.FIPS.180-4) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — R. Shirey, IETF, August 2007. Accessed 2026-11-23.
- [MITRE CWE-367: Time-of-check Time-of-use Race Condition](https://cwe.mitre.org/data/definitions/367.html) — MITRE, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
