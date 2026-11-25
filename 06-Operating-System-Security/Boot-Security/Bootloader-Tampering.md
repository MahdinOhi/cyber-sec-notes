---
title: Bootloader Tampering
aliases:
  - Bootloader Modification
tags:
  - operating-system-security
  - boot-security
  - malware
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bootloader Tampering

Bootloader tampering is the unauthorised modification of a bootloader or its configuration. It is a defensive topic: understanding it helps detect and prevent changes to the code that loads the kernel.

> [!info]+ Key idea
>
> A bootloader chooses the kernel and passes parameters. Changing it changes what runs next. Signature verification, file hashing, and boot entry monitoring detect and prevent tampering.

## 1. Fundamentals: Why the bootloader is a target

The bootloader runs before the kernel and decides which kernel to load. It also prepares the starting environment for that kernel, including the command line and initial RAM disk. This gives it influence over more than just kernel selection. Anyone who controls it can load a modified kernel, change parameters, or chain to another loader. All three paths bypass controls that start later. The bootloader is stored in the EFI System Partition or in boot sectors, which are writable by privileged users. See [[Bootloaders]] and [[Boot-Managers]].

Tampering can target the bootloader file, its configuration, the boot entry that points to it, or the parameters it passes. Each requires a different detection method, so a single check is not enough. Each changes boot behaviour in a different way. See [[EFI-System-Partition]] and [[UEFI-Variables]].

> [!note]+ Terminology
>
> "Tampering" means an unauthorised change. "Chain loading" means one loader starts another. "Kernel parameter" is data passed to the kernel at startup. "Boot entry" is a UEFI variable that points to a loader.

### 1.1 Forms of tampering

- Replacing the bootloader file with a modified version.
- Editing the configuration to add a malicious boot option.
- Changing a boot entry to point to a different loader, including a one-time boot entry.
- Adding kernel parameters that disable security features.
- Adding a new boot entry that chain-loads attacker code. See [[Bootkits]].

### 1.2 Defensive scope

This note describes mechanisms conceptually for defenders. It does not provide instructions for modifying bootloaders on systems without authorisation. Procedures are for labs and authorised analysis. Security teams benefit from understanding the mechanism because it explains which evidence is meaningful. It also helps when reading vendor advisories and incident reports. See [[Boot-Hardening]].

## 2. Technical internals: What changes

The flowchart below shows tampering targets with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Bootloader file in ESP"] --> B["File replaced with modified version"]
    C["Bootloader configuration"] --> D["Configuration edited"]
    E["UEFI boot entry"] --> F["Boot entry redirected"]
    G["Kernel parameters"] --> H["Security features disabled"]
    B --> I["Modified boot chain"]
    D --> I
    F --> I
    H --> I
    I --> J["Operating system starts under attacker control"]
```

Tampering can affect the bootloader file, configuration, boot entry, or parameters. Each leads to a modified boot chain. The diagram shows why a review that checks only one of these is incomplete. See [[Signature-Verification]].

### 2.1 File replacement

Replacing a signed bootloader with an unsigned version is blocked by Secure Boot. Replacing it with a signed but vulnerable version can succeed until the signature is revoked. This is why revocation updates matter as much as enforcement. File hashing detects both because the bytes differ from the approved version. See [[PK-KEK-db-dbx]].

### 2.2 Configuration editing

GRUB configuration and Windows Boot Configuration Data are data, not code. Bootloaders read them before operating system access control is active. They are not covered by signature verification in most setups, which makes them a common target. An attacker with write access can add a boot option or change a default. Hash the configuration files as part of the baseline. A change without a matching change record deserves investigation. See [[Boot-Managers]].

### 2.3 Boot entry changes

UEFI boot entries are stored in authenticated variables. A platform in user mode with Secure Boot requires a signature to change them. This blocks an ordinary privileged attacker. An attacker with physical access or a misconfigured platform may still change them. A platform in setup mode accepts changes without a signature. Review `efibootmgr -v` or `bcdedit /enum` output regularly. A difference from the baseline is a review trigger even when the machine boots normally. Normal boot behaviour is not evidence of an untampered chain. See [[UEFI-Variables]].

### 2.4 Kernel parameter changes

Parameters can disable security modules, start a shell, or change the root device. They are data and are not signed with the kernel. A signed loader can therefore pass parameters that change the behaviour of a signed kernel. A bootloader menu without a password allows anyone with physical access to edit them. This can disable mandatory access control, change the root device, or start a privileged shell. See [[Linux-Boot-Process]]. See [[Linux-Boot-Process]].

### 2.5 Chain loading abuse

An attacker can add a boot option that chain-loads another loader. If the new loader is signed by a trusted key, firmware accepts it. The chain then continues under attacker control even though every individual signature is valid. This is why boot policy must limit which trusted loaders may be used. Review all boot entries, not only the default. See [[Chain-of-Trust]].

## 3. Security analysis: Detection and prevention

Detection relies on comparing current state with a trusted baseline.

- Hash bootloader files and configuration.
- Review boot entries and boot order.
- Check the kernel command line at runtime.
- Verify signatures of boot components.
- Monitor writes to the EFI System Partition, which are rare in normal operation outside planned updates. Unexpected writes are a strong signal because legitimate changes are rare and usually documented. See [[Firmware-Integrity-Monitoring]].

Prevention relies on Secure Boot, menu passwords, file permissions, physical security, and current revocations. No single control covers every tampering path. This is why baseline comparison remains useful even on systems with Secure Boot enabled. See [[Boot-Hardening]].

> [!warning]+ Signatures cover code, not configuration
>
> A signed bootloader can pass arbitrary parameters to a signed kernel. Protect the menu and baseline the configuration.

### 3.1 Threat summary

| Change | Prerequisite | Detection | Prevention |
|---|---|---|---|
| File replacement | Write to ESP | File hashes and signature check | Secure Boot |
| Configuration edit | Write to boot config | Configuration hashes | File permissions |
| Boot entry redirect | Variable write | Boot entry baseline | Authenticated variables |
| Parameter edit | Menu access | Command line comparison | Menu password |

### 3.2 Real-world pattern

A machine boots normally but has an extra boot entry that is rarely used. The attacker added it for persistence. A baseline of boot entries reveals the change. See [[Bootkits]].

## 4. Practical implementation: Checking for tampering

### 4.1 Linux inspection

```bash
# List UEFI boot entries
efibootmgr -v

# Hash EFI applications
sudo find /boot/efi/EFI -type f -name "*.efi" -exec sha256sum {} \;

# Show the active kernel command line
cat /proc/cmdline

# Show GRUB configuration entries
sudo grep -n "menuentry\|linux\|initrd" /boot/grub/grub.cfg | head -40
```

Purpose and options. `efibootmgr -v` lists entries. `find` with `-exec sha256sum` hashes files. `/proc/cmdline` shows parameters. `grep` shows GRUB entries. Root is needed for some files. Expected output includes boot paths, hashes, parameters, and menu entries. Compare each category with a baseline collected from the approved build. See [[Boot-Log-Analysis]].

### 4.2 Windows inspection

```powershell
# List all boot configuration objects
bcdedit /enum all

# Confirm Secure Boot
Confirm-SecureBootUEFI
```

Purpose and options. `bcdedit /enum all` lists boot entries. `Confirm-SecureBootUEFI` reports state. Reading needs no elevation. Expected output includes boot manager and loader objects. Review for unexpected entries, paths, or parameters. See [[Windows-Boot-Process]].

### 4.3 Verify a loader signature

```bash
# Verify an EFI application offline
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `sbverify` checks an embedded signature. `--cert` supplies the trusted certificate. Run on a trusted machine. Expected output is a verification result. A failure may mean the file changed or that the wrong certificate was supplied. See [[Signature-Verification]].

> [!note]+ Authorised use only
>
> Inspect systems you own or are authorised to analyse. Use a lab machine for experiments that change boot configuration. A mistake on a production host can make it unbootable.

## 5. Advanced topics: Trusted boot configuration

Enterprises treat boot configuration as managed state. They record boot entries, loader hashes, and command lines during build. Changes require an approved process. Measured boot can record configuration into PCRs so a change is visible to a verifier. This is especially useful for configuration that cannot be signed. See [[Measured-Boot]].

Signed configuration is an emerging approach that treats configuration as part of the verified boot payload. A unified kernel image signs the kernel, initial RAM file system, and command line together. This closes the gap where parameters were unsigned. See [[Initramfs]].

Research topics include automatic detection of boot entry changes and attestation of boot configuration. See [[TPM-Attestation]].

### 5.1 Recovery guidance

Rebuild boot configuration from trusted templates rather than copying files from the suspect machine. Verify the result against the baseline. Reinstall the bootloader from vendor or distribution media. Revoke any compromised signing key and confirm the revocation reached the firmware database. Rotate credentials if the tampered chain may have captured them. Rotation must be done from a trusted device. See [[Boot-Hardening]].

## More depth: Defensive configuration management

### 5.2 Baseline contents

A boot baseline should include boot entries from `efibootmgr` or `bcdedit`, hashes of every EFI application, hashes of bootloader configuration files, the kernel command line, and the Secure Boot state. Capture it during provisioning from a trusted image, before the machine is exposed to users. A baseline captured later may already include an attacker's change. Rebuild the baseline from clean media when in doubt. Store it outside the machine. Compare after updates and during investigations. Each item covers a different tampering path. Missing one item leaves a gap that the others cannot fill. See [[Firmware-Integrity-Monitoring]].

### 5.3 Why non-default entries matter

Attackers often add a new boot entry rather than changing the default, because the machine continues to behave normally. The malicious entry is used once or kept for persistence. Reviewing only the default boot option misses this. Compare the full boot order and all entries with the baseline. Record the one-time boot variable as well, because it can redirect a single boot. See [[Boot-Managers]].

### 5.4 Protecting configuration files

GRUB configuration on Linux and the BCD store on Windows are data files. They are not signed in most setups. Protection comes from file permissions and restricting administrative access. On Linux, root is required to write them. On Windows, administrator rights are needed. Limiting those rights removes the common path to tampering. This is why administrative privilege is a high-value target for attackers seeking persistence. See [[UEFI-Variables]].

### 5.5 Boot menu passwords

A bootloader menu often allows editing kernel parameters or starting a rescue shell. Without a password, a person with physical access can change boot behaviour. Setting a menu password is a standard hardening step. It does not protect against an attacker who can modify boot files with operating system privileges. File permissions and Secure Boot are needed for that case. A layered approach covers more paths. See [[Boot-Hardening]].

### 5.6 Signed configuration with unified images

A unified kernel image bundles the kernel, initial RAM file system, and command line into one signed file. Firmware verifies the whole bundle. This closes the common gap where parameters were unsigned. It also reduces the number of files an attacker can target, which simplifies baseline comparisons. It also simplifies measurement because one hash covers all three. See [[Kernel-Loading]].

### 5.7 Revocation and vulnerable loaders

When a signed bootloader has a serious vulnerability, its signature is added to `dbx`. Devices that apply the revocation refuse to load it. A machine with an old revocation list remains exposed. This is a common finding during assessments of devices that missed firmware or operating system updates. Check the list contents, not only the update status. Include revocation coverage in boot reviews by checking the `dbx` variable on representative devices. Update success does not prove the list changed. Verify the `dbx` contents directly. See [[PK-KEK-db-dbx]].

### 5.8 Common misconceptions

A common misconception is that Secure Boot prevents all boot tampering. It prevents unsigned code, not configuration changes or abuse of signed vulnerable code. Another is that a clean boot proves the chain is untampered. A malicious loader can boot normally and present a clean view of the system. Integrity evidence from outside the machine is more reliable. A trusted baseline is more useful than a visual check. A third is that boot entries are stored on the disk. They are stored in firmware NVRAM and survive disk replacement. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Record boot entries and boot order. Hash EFI applications and configuration files. Check the kernel command line. Verify signatures of boot components. Confirm revocations are current. Confirm menu password protection. Investigate any change without an approved record. Preserve the current configuration before rebuilding it. See [[Boot-Hardening]].

## Case study: Extra boot entry after administrative compromise

### Background

A workstation was found to have an extra UEFI boot entry pointing to an unfamiliar loader. The default boot option was unchanged, so the machine appeared normal. The entry was found only during a scheduled configuration review. No user had reported a problem because the default boot path was unchanged.

### What happened

Investigators compared boot entries with the build baseline and found the extra entry. The loader was signed by a certificate that had been added for a legacy project. It chain-loaded a component that loaded before the operating system's security agent. The attacker had gained administrative access and added the entry for persistence. The certificate had been enrolled months earlier and never removed.

### Response and lesson

The team removed the entry, revoked the certificate, and rebuilt the machine from trusted media. They added boot entry review to their incident checklist and restricted who could add certificates. They also required a change record for any new signing certificate. The unused certificate was removed from every machine in the fleet. The incident shows that non-default boot entries deserve attention. See [[UEFI-Variables]] and [[PK-KEK-db-dbx]].

Because boot configuration survives a disk reinstall, a machine compromised at the bootloader layer should be rebuilt with new boot media rather than repaired in place.

Regular review of boot entries remains important even when Secure Boot is enabled and user mode is confirmed.

A machine that boots normally can still have an unexpected boot entry, so behaviour alone is not evidence of integrity.

## Related notes

- [[Bootloaders]] — the modified component.
- [[Boot-Managers]] — configuration sources.
- [[Bootkits]] — malware using tampering.
- [[Signature-Verification]] — signature checks.
- [[UEFI-Variables]] — boot entries.
- [[Boot-Hardening]] — defenses.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [efibootmgr manual](https://www.man7.org/linux/man-pages/man8/efibootmgr.8.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [MITRE ATT&CK: Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547/) — MITRE. Accessed 2026-11-25.
