---
title: Signature Verification
aliases:
  - Boot Signature Verification
  - Authenticode Verification
tags:
  - operating-system-security
  - boot-security
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Signature Verification

Signature verification is the cryptographic check that determines whether a boot component was signed by a trusted key and has not been changed. It is the mechanism behind Secure Boot and kernel module signing.

> [!info]+ Key idea
>
> A signature proves that exact bytes were signed by a private key whose public half is trusted. Verification recomputes a hash and checks the signature. Any change to the file breaks the check.

## 1. Fundamentals: What a signature proves

Digital signatures use public key cryptography. The signer computes a hash, a fixed-length fingerprint of the data, and encrypts it with a private key. The result is the signature. A verifier recomputes the hash of the data and uses the public key to check the signature. If both match, the data came from the holder of the private key and was not altered. See [[UEFI-Secure-Boot-Keys]].

A signature answers two questions. Did this data come from the expected signer? Was it changed since signing? It does not answer whether the code is safe or free of bugs. A perfectly valid signature can be attached to malicious code if the signing key was stolen. This distinction is the source of most mistakes in interpreting verification results. A signed component with a vulnerability is still valid until its signature is revoked. See [[PK-KEK-db-dbx]].

> [!note]+ Terminology
>
> A "hash" is a fixed-length value computed from data. "Public key cryptography" uses a private key to sign and a public key to verify. "Authenticode" is the signature format used for EFI applications and Windows binaries. "Certificate" binds a public key to an identity.

### 1.1 Hash functions in signatures

Common hash functions include SHA-256 and SHA-384. A hash function produces a short value from any input and changes completely when the input changes. Verification uses the same hash function the signer used. If the file uses a hash algorithm the firmware does not support, verification fails. Older algorithms such as SHA-1 are deprecated because of collision weaknesses, where two different inputs can produce the same hash. A collision could let an attacker substitute a different file while keeping a valid signature. Firmware that only supports old hashes cannot provide strong verification. See [[Firmware-Security]].

### 1.2 Signature formats in boot

EFI applications carry an Authenticode-style signature in a table inside the file. Windows boot components use the same format. Linux kernel modules use a signature appended to the module file. Unified kernel images place the signature over the whole bundle. This means the command line and initial RAM file system are covered by the same signature as the kernel. It is one of the few ways to bring configuration data under signature verification. The format matters because tools must know where to look for the signature and which hash to use. See [[Kernel-Loading]].

### 1.3 Historical background

Code signing grew from software distribution needs. Vendors needed a way to prove that a downloaded program was authentic. UEFI adopted the idea for boot components. Secure Boot made signature verification a platform requirement rather than an option. See [[Secure-Boot-Architecture]].

### 1.4 Signature versus hash comparison

It is useful to distinguish verifying a signature from comparing a hash. A hash comparison against a stored value detects changes but depends on the stored value being trustworthy. A signature adds a cryptographic proof of who produced the value. For boot security, signatures are stronger because trust is anchored in a private key rather than in a file that an attacker could also edit. Measured boot uses hashes recorded in hardware-protected registers, which provides a different kind of assurance. See [[TPM-Measurements]].

### 1.5 Where verification is performed

Verification can happen in firmware, in a bootloader, in the kernel, or in user space. Firmware verifies the first EFI application. A bootloader can verify the kernel. The kernel verifies modules. User-space package managers verify packages. Each place has a different key store and a different failure behavior. A complete security review covers all of them, not only the firmware step. See [[Chain-of-Trust]].

## 2. Technical internals: The verification process

The flowchart below shows verification with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware loads boot component"] --> B["Locate embedded signature"]
    B --> C["Compute hash of component bytes"]
    C --> D["Decrypt signature with public key"]
    D --> E["Compare computed hash with signed hash"]
    E --> F{"Hashes match"}
    F -->|No| G["Reject component"]
    F -->|Yes| H{"Signature in dbx"}
    H -->|Yes| G
    H -->|No| I{"Signature in db"}
    I -->|No| G
    I -->|Yes| J["Execute component"]
```

Firmware finds the signature, computes a hash, and compares it with the signed hash stored in the file. It then checks the revocation database and the allowed database. A component passes only when the hash matches, the signature is not revoked, and the signature is allowed. See [[PK-KEK-db-dbx]].

### 2.1 What is hashed

Authenticode does not hash every byte of an EFI file. Certain fields, such as the checksum and the certificate table entry, are excluded because they change when a signature is added. Tools that verify signatures know these rules. Firmware follows the same rules, so a tool that ignores them will report a mismatch that does not exist in practice. A reviewer who hashes the whole file manually will not reproduce the Authenticode hash. Understanding this avoids false alarms during investigation. See [[Boot-Log-Analysis]].

### 2.2 Enrollment and trust chain

Verification uses public keys from the platform's key databases. The certificate in the signature identifies which key to use. A component signed by an unknown certificate is rejected even if the signature mathematics is correct. Firmware checks whether that certificate is in `db` and not in `dbx`. The hierarchy that manages these variables is described in [[UEFI-Secure-Boot-Keys]].

### 2.3 Linux module signing

Linux can require kernel modules to be signed. The public key is compiled into the kernel, and the private key stays with the build system. When `CONFIG_MODULE_SIG_FORCE` is enabled, an unsigned module is rejected. This extends the boot chain into runtime. It does not protect against vulnerabilities in a signed module. See [[Kernel-Loading]].

### 2.4 Offline verification with sbverify

The `sbverify` tool checks an EFI application against a supplied certificate. It is part of the sbsigntool package. Use it on a trusted machine to inspect a file taken from another system. Never rely on the machine under investigation to perform the check, because its tools may also be modified. A successful result confirms that the file was signed by the matching private key. It does not prove the file is safe. See [[Linux-Secure-Boot]].

### 2.5 Failure behavior

A failed verification at boot usually stops startup and displays an error. The operating system may not start far enough to write a log. Record the message on screen during an incident. After startup, a failed module signature produces a kernel message that can be read from the journal. See [[Secure-Boot-Troubleshooting]].

### 2.6 Certificate chains

A signature may include a certificate rather than just a public key. The certificate chains to a trusted root. Firmware checks that the chain ends in a certificate present in `db`. A certificate that chains to an untrusted root is rejected. Some firmware does not build full chains and instead requires an exact certificate match, so behaviour varies across platforms. Review the tool output on your hardware rather than assuming standard behaviour. See [[UEFI-Secure-Boot-Keys]].

### 2.7 Timestamp and validity

Certificates have validity periods. A signature made with a certificate that has expired may still be accepted by firmware, which often does not check wall-clock time. User-space tools may check validity and report an expired certificate. This difference can produce confusing results when comparing offline verification with boot behaviour. Record both results during an investigation.

## 3. Security analysis: Verification threats

- Compromised signing key. An attacker can sign malicious components that pass verification. Revocation is the response.
- Vulnerable signed component. The signature is valid but the code has a flaw. Revocation and updates are needed.
- Hash weakness. An obsolete hash algorithm can be attacked. Use current algorithms.
- Signature stripping. Removing a signature produces an unsigned file, which fails verification where enforced.
- Misconfigured trust. A broad certificate in `db` accepts more code than intended. See [[Boot-Hardening]].

> [!warning]+ Verification is not scanning
>
> A valid signature says nothing about whether the code is malicious. A signed implant passes every check until its certificate is revoked.

Root cause: trust reduces to key protection and hash strength. Detection includes checking signatures offline, baselining signed files, and monitoring revocations. Mitigation includes protecting private keys, current algorithms, narrow enrollment, and measured boot. See [[Measured-Boot]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Key compromise | Private key access | Malicious signed code | Key protection and revocation |
| Vulnerable signed code | Valid signature | Verification bypass | Revocation and updates |
| Weak hash | Obsolete algorithm | Possible forgery | Current hash algorithms |
| Broad trust | Enrollment decision | Excess code accepted | Review certificates |

### 3.2 Real-world pattern

A common incident involves a machine that boots a signed but vulnerable bootloader after a flaw is announced. The signature is valid, so Secure Boot reports no problem. Recovery requires applying a revocation update and reinstalling from trusted media. The lesson is that verification is a point-in-time judgement that must be updated. See [[Bootloader-Tampering]].

### 3.3 Denial of service through verification

Verification failures can be used for denial of service. An attacker with write access can replace a signed bootloader with an unsigned file. Firmware then refuses to boot the machine. The attacker does not gain code execution, but the user loses access. Recovery requires trusted media and possibly key repair. This is why write access to boot files must be restricted even when Secure Boot is enabled. See [[Boot-Hardening]].

## 4. Practical implementation: Verifying signatures

### 4.1 Linux offline verification

```bash
# Verify an EFI application against a certificate
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi

# List the signature information embedded in the file
sbverify --list /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `sbverify` checks embedded signatures. `--cert` supplies the certificate. `--list` prints embedded signatures without verifying. No root is needed for reading. Expected output is a verification result or a signature list. A common error is a certificate that does not match the signer, which produces a failure even for a valid file. Store trusted certificates separately from the files you are inspecting.

### 4.2 Check kernel module enforcement

```bash
# Check whether module loading is disabled
cat /proc/sys/kernel/modules_disabled

# Inspect kernel configuration for signature enforcement
grep CONFIG_MODULE_SIG /proc/config.gz 2>/dev/null || echo "config not exposed"
```

Purpose and options. The first command shows whether modules can be loaded at all. The second looks for module signature settings in the kernel configuration, which is not exposed on every distribution. No root is needed. Expected output is a value and possibly configuration lines. See [[Kernel-Loading]].

### 4.3 Windows signing checks

```powershell
# Verify the signature of a Windows binary
Get-AuthenticodeSignature -FilePath "C:\Windows\System32\winload.efi" |
    Format-List Status, StatusMessage, SignerCertificate
```

Purpose and options. `Get-AuthenticodeSignature` checks a file's signature. Expected output includes a status such as `Valid` and signer details. Reading needs no elevation. A common error is an `UnknownError` status on a file without a signature. See [[Windows-Secure-Boot]].

> [!note]+ Safety
>
> Inspect files on a trusted system. Do not execute files from an untrusted machine. Use a virtual machine for hands-on analysis.

## 5. Advanced topics: Verification beyond boot

Signature verification extends into package management, driver signing, and application control. Each uses the same cryptographic idea with different key stores. A strong boot chain loses value if the operating system then loads unverified packages or drivers. Organisations should align these key stores so a single compromise does not affect all layers. See [[Boot-Hardening]].

Unified kernel images simplify verification by combining the kernel, initial RAM file system, and command line into one signed object. This closes the common gap where the command line and archive are unsigned. The cost is that any change requires rebuilding and re-signing the image. See [[Initramfs]].

Research topics include post-quantum signatures for boot, formal verification of signature parsing code, and hardware-accelerated verification. Each addresses the long-term strength of the mechanism.

### 5.1 Operational checklist

Keep signing private keys offline. Use current hash algorithms. Verify boot components on a trusted system before deploying them. Record expected signatures as a baseline. Apply revocations promptly. Confirm that module signing is enforced where required. Review signed components after any security advisory. Include a test that replaces a signed file with an unsigned copy in a lab and confirms the machine refuses to boot. This proves enforcement is active. See [[Firmware-Integrity-Monitoring]].

## Case study: A signed file that was still malicious

### Background

A security team found a bootloader file on a machine that had been compromised. The file carried a valid signature from a well-known vendor. A junior analyst argued that a valid signature meant the file was safe and should be ignored.

### What happened

Senior investigators explained that the signature only proved the file had not changed since the vendor signed it. The vendor's signing key had been stolen months earlier, and the attacker used it to sign a malicious loader. The revocation list on the affected machine was out of date, so firmware accepted it. The signature was technically valid while the file was malicious. The team applied the revocation update, rebuilt the machine, and began tracking vendor key incidents.

### Response and lesson

The organisation changed its process. It now treats a security advisory about a signing key as an urgent event. It verifies revocation coverage across the fleet rather than assuming updates applied. It records the hash of every approved bootloader so a new file with a valid signature still triggers review. It also trains analysts on the difference between authenticity and safety. The team added a record of expected signers for every boot component, so a file signed by an unexpected but trusted certificate would still be flagged for review. The incident showed that signature verification is a necessary control, not a sufficient one. See [[UEFI-Secure-Boot-Keys]] and [[PK-KEK-db-dbx]].

A valid signature proves authenticity and integrity but says nothing about whether the code is safe.

## Related notes

- [[UEFI-Secure-Boot-Keys]] — keys used in verification.
- [[PK-KEK-db-dbx]] — allowed and revoked databases.
- [[Secure-Boot-Architecture]] — verification in the chain.
- [[Linux-Secure-Boot]] — shim and machine owner keys.
- [[Windows-Secure-Boot]] — Windows signing policy.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Get-AuthenticodeSignature](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-authenticodesignature) — Microsoft. Accessed 2026-11-25.
- [sbsigntool documentation](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/sbsigntools.git) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: module signing](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
