---
title: Confidentiality
aliases:
  - Secrecy
  - Confidentiality Objective
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Confidentiality

> [!info]+ Key idea
>
> Confidentiality means information is available only to authorised parties. On a host it is enforced by access control and encryption working together; a failure of either one can expose data even when the other is working.

## Definition and scope

Confidentiality is the property that information is not made available or disclosed to unauthorised individuals, entities, or processes. It applies to data in three states: at rest (stored on disk or in a database), in transit (moving across a network), and in use (held in memory while a program processes it).

It is tempting to reduce confidentiality to encryption. Encryption is one mechanism, but a system can be encrypted at rest and still leak everything through a world-readable export directory, an over-privileged service, or an error message that echoes secrets. Confidentiality is a property of the whole path from storage to consumer.

Confidentiality also has a time dimension. Data may be sensitive today and harmless in ten years, or the reverse. Classification and retention decisions therefore affect how long protective controls must hold. See [[Security-Policies-and-Procedures]] for the governance side.

## Why it matters at the system layer

Applications rarely decide on their own who may read a file. They ask the operating system, which evaluates permissions, group memberships, and access control lists. That makes the host the enforcement point. If the host's identity system is wrong, every application inherits the mistake.

Three system-layer facts follow.

First, access control depends on authentication. If an attacker can log in as a legitimate user, the permission bits look correct while the outcome is wrong. This is why [[Authenticity]] and [[Accountability]] are tightly coupled to confidentiality.

Second, privileged processes bypass ordinary controls. A service running as root can read almost any file. The question "which account runs this service?" is therefore a confidentiality question, not just an operational one.

Third, data in memory is hard to protect. Once decrypted for processing, it exists in RAM where a debugger, a memory dump, or a kernel-level attacker can read it. Disk encryption does nothing at that point.

## Mechanisms

### Access control

Access control is the set of rules that decides which identity may perform which action on which object. On Linux the traditional model assigns each file an owner, a group, and three sets of permission bits: read, write, and execute for owner, group, and others. A process is allowed an action based on its effective user and group IDs.

The `ls -l` command shows these bits. The following example uses a file in a lab directory.

```bash
# Example output on Ubuntu 24.04 (illustrative)
ls -l /etc/shadow /etc/passwd
# -rw-r----- 1 root shadow  912 Nov 20 09:14 /etc/shadow
# -rw-r--r-- 1 root root   2481 Nov 20 09:14 /etc/passwd
```

Reading the first field left to right: the leading `-` means a regular file, `rw-` gives the owner read and write, `r--` gives the group read only, and `---` gives others nothing. The shadow file (which stores password hashes) is owned by root and readable by the shadow group; other users cannot read it. The passwd file is world-readable because many programs need account names, but it does not contain password hashes.

Access control lists (ACLs, an extended permission mechanism that can name specific users) provide finer control:

```bash
getfacl /etc/shadow 2>/dev/null
# Example output (illustrative)
# # file: etc/shadow
# # owner: root
# # group: shadow
# user::rw-
# group::r--
# other::---
```

The `2>/dev/null` redirects error output away; you need appropriate privileges for some files. The `user::`, `group::`, and `other::` lines are the base entries; named user or group entries would appear if set. ACLs are useful but also easy to overlook, so audit them when investigating exposure.

On Windows,NTFS permissions are inspected with `icacls`:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
icacls C:\LabData
# C:\LabData NT AUTHORITY\SYSTEM:(I)(F)
#             BUILTIN\Administrators:(I)(F)
#             LABHOST\labuser:(I)(M)
#             Everyone:(I)(RX)
```

`(F)` is full control, `(M)` modify, `(RX)` read and execute, and `(I)` means inherited from a parent. The `Everyone:(RX)` entry is a common source of unintended disclosure.

### Encryption

Encryption transforms data into a form that cannot be read without the correct key. It protects confidentiality when an attacker obtains the storage medium or intercepts the network traffic, because they get ciphertext rather than plaintext.

At rest, full disk encryption (for example LUKS on Linux or BitLocker on Windows) protects data on a lost or stolen device. Module 2 introduces the concept in [[Disk-Encryption]], and Module 6 covers policy, key escrow, and recovery in [[Endpoint-Disk-Encryption]]. File- and database-level encryption protect narrower sets of data and can be applied where full disk encryption is insufficient, such as a shared database.

In transit, Transport Layer Security (TLS) provides an encrypted channel between a client and a server. Module 3 covers server configuration in [[TLS-Configuration]] and key lifecycle in [[Certificate-Management]]; the TLS handshake itself is explained in `01-Networking-Fundamentals/Protocols/TLS.md` and is not repeated here.

A crucial limitation: encryption protects data at the boundaries, not inside a running process. If an attacker controls the process or the kernel, they read plaintext from memory. This is why host hardening and confidentiality are inseparable.

### Classification and handling rules

Classification assigns a sensitivity label to information, such as public, internal, confidential, or restricted. The label determines storage requirements, who may access it, how it may be transmitted, and how it must be destroyed. Without classification, an organisation cannot decide where encryption is worth its cost.

A practical classification scheme states, for each level, who may grant access, which controls are mandatory, and how violations are handled. Technical controls then enforce what they can: a label alone does not stop a copy, but a data loss prevention rule that looks for the label can.

### Separation and minimisation

Confidentiality is also achieved by not holding data at all, or by limiting what any one component can see. Techniques include data minimisation (collect only what is needed), tokenisation (replace sensitive values with non-sensitive references), and partitioning (keep different tenants or departments on separate systems). These reduce the value of any single compromise.

## Attacks against confidentiality

### Disclosure

Disclosure is the straightforward case: data reaches someone who should not have it. Causes include misconfigured permissions, exposed network shares, plaintext credentials in configuration files, accidental email, and stolen backups.

A particularly common system-layer cause is an over-broad permission introduced for convenience. For example, granting a directory `0777` (read, write, and execute for everyone) because an application kept failing makes every user on the host a reader of everything in it.

### Privilege abuse and escalation

An account with excessive privileges can read data outside its need to know. Escalation raises the privileges further. A service that runs as root and is compromised by a remote flaw becomes a general-purpose file reader. This connects directly to [[Principle-of-Least-Privilege]] and to the breach story in [[Introduction-to-System-Security]].

### Side channels

A side channel is an indirect path through which information leaks without any explicit read of the protected object. Side channels matter because they bypass access control entirely: the rules are followed, yet information escapes.

Common examples include:

- Timing analysis: the time a operation takes depends on secret data. Comparing a supplied value against a stored secret byte by byte and stopping at the first mismatch allows an attacker to guess the secret one byte at a time.
- Cache side channels: a shared CPU cache reveals which memory a victim process touched, because accessing cached data is faster. This has been used to recover encryption keys from other processes on the same physical host.
- Power and electromagnetic analysis: measuring a device's power consumption or emissions can reveal operations performed during cryptography, especially on smart cards and embedded devices.
- Error messages and verbose failures: a login form that says "user not found" versus "wrong password" tells an attacker which usernames exist, a form of information disclosure that supports further attack.
- Traffic analysis: even encrypted traffic reveals metadata such as who talks to whom, when, and how much. Metadata can be highly sensitive.

Side-channel defences include constant-time algorithms (code whose execution time and memory access pattern do not depend on the secret), blinding, noise, cache partitioning, and reducing the detail in error messages. These are advanced topics; the key point now is that access control alone cannot stop them.

> [!important]+ Confidentiality is not a single switch
>
> Encryption, permissions, classification, and side-channel resistance protect different parts of the path. An attacker needs only one gap.

## Detection and verification

Confidentiality failures are often silent, so detection depends on observing access and exposure.

- Audit file access. Linux `auditd` can record reads of specific paths; Windows Advanced Audit Policy can do the same. Analysis of those records is covered in [[Logging-and-Auditing]] and Module 6.
- Look for exposure. Search for world-readable sensitive files and for secrets accidentally committed to source control. Module 7 covers secret detection in [[Secrets-Detection]].
- Monitor for unusual transfers. Large outbound transfers, access at odd hours, or a service account reading data it never read before are useful signals.
- Verify encryption state. Confirm that disk encryption is active and that TLS is configured with current versions before assuming data is protected.

A simple lab check for over-permissive files uses `find`:

```bash
# Find world-writable regular files on one filesystem (lab only, read-only)
# Example output (illustrative)
find / -xdev -type f -perm -0002 -print 2>/dev/null | head -n 10
# /tmp/labfile.tmp
# /var/tmp/cache/session.dat
```

The `-xdev` flag keeps the search on one filesystem, `-type f` selects regular files, `-perm -0002` matches anything with the "other write" bit set, and `2>/dev/null` hides permission errors. World-writable files are primarily an integrity risk (anyone can modify them), but they also enable disclosure when the file contains secrets. Review each result rather than deleting blindly; some directories rely on permissive settings by design.

To audit which users exist and can log in — the identities to whom confidentiality is granted — use:

```bash
# Example output (illustrative)
getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $3}'
# labuser 1001
# svc_backup 1002
```

`getent passwd` reads the system account database (local files plus directory services, if configured). The `awk` filter shows accounts with UIDs in the usual range for human and service accounts. Unexpected accounts are a confidentiality red flag because they can read whatever their groups allow.

## Mitigation and design guidance

A layered approach works best:

1. Identify and classify the data, so you know what needs protection.
2. Remove unnecessary copies and access, reducing the number of places data can leak.
3. Apply least privilege to accounts and services; separate duties where one person should not control a whole process.
4. Encrypt at rest and in transit, with keys managed separately from the data.
5. Restrict privileged paths: full administrators can defeat most confidentiality controls, so limit their number and monitor them.
6. Handle secrets properly — never hardcode passwords, and use a secrets manager or protected store.
7. Reduce side channels in sensitive code, and avoid revealing detailed errors to untrusted users.
8. Verify continuously with audits and tests.

Each item maps to controls discussed later: [[Principle-of-Least-Privilege]], [[Defense-in-Depth]], [[Security-Controls]], and the hardening modules.

> [!warning]+ Lab safety
>
> The read-only commands above are safe. Changing permissions with `chmod`, `chown`, or `icacls` can break services or lock you out. In a lab, take a snapshot first, change one thing at a time, and verify with a read command after each change.

## Advanced considerations

In virtualised and cloud environments, confidentiality depends on isolation between tenants and on the hypervisor, since a compromised hypervisor can read guest memory. Hardware features such as encrypted virtual machine memory exist to limit this, but they change the trust model rather than removing it.

Backups deserve separate attention. They often contain the most sensitive data in the least protected place, and they are a favourite target of ransomware operators who threaten disclosure. Encrypt backups, restrict restore credentials, and keep at least one copy isolated from the production environment.

Finally, confidentiality can be lost through legal or organisational channels: lawful requests, insider action, or a vendor with excessive access. Technical controls cannot solve these alone, which is why policy, contracts, and accountability matter alongside encryption.

## Summary

Confidentiality keeps information in authorised hands. It is enforced by access control, encryption, classification, and data minimisation, and it is undermined by over-privilege, misconfiguration, disclosure, and side channels. Because failures are often invisible, verification through auditing and exposure checks is part of the control, not an optional extra.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [FIPS 199: Standards for Security Categorization of Federal Information and Information Systems](https://doi.org/10.6028/NIST.FIPS.199) — National Institute of Standards and Technology, February 2004. Accessed 2026-11-23.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — R. Shirey, IETF, August 2007. Accessed 2026-11-23.
- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), 1975. Accessed 2026-11-23.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE, current. Accessed 2026-11-23.
