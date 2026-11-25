---
title: PK KEK db and dbx
aliases:
  - Secure Boot Key Databases
  - PK KEK db dbx
tags:
  - operating-system-security
  - boot-security
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PK, KEK, db, and dbx

The variables PK, KEK, db, and dbx are the four authenticated UEFI variables that implement Secure Boot trust. They establish ownership, authorise updates, list trusted signatures, and list revoked signatures.

> [!info]+ Key idea
>
> PK owns the platform, KEK authorises database changes, db lists what is allowed, and dbx lists what is forbidden. A boot component must be allowed in db and absent from dbx to run.

## 1. Fundamentals: The four variables

The Platform Key (`PK`) is the top of the hierarchy. It has one or more entries and gives its owner control over the platform. The Key Exchange Key (`KEK`) can sign updates to the databases. The signature database (`db`) holds certificates or signatures that firmware accepts. The forbidden signature database (`dbx`) holds certificates or signatures that firmware must reject. See [[UEFI-Secure-Boot-Keys]].

These variables are authenticated, so writes require a valid signature with the correct key. This protects them from an attacker with operating system privileges. An ordinary administrator cannot change a key variable without the correct private key, even though they can read it. This is a deliberate design choice: boot trust must survive a compromised operating system. The rules are as follows. Changing PK requires the current Platform Key. Changing KEK requires the Platform Key. Changing db or dbx requires a Key Exchange Key. This tiered rule means the most powerful key is used least often, which reduces exposure. See [[UEFI-Variables]].

> [!note]+ Terminology
>
> "Revocation" means marking a signature as no longer trusted. "Owner GUID" identifies who created a database entry. "Signature list" is the binary format used inside these variables.

### 1.1 Why four variables

Separating roles limits the damage from a single key compromise. The Platform Key is used rarely and can be kept offline. The Key Exchange Key is used for database updates. The databases themselves are read on every boot. This design keeps the most powerful key away from routine operations.

### 1.2 Allow and deny order

Firmware checks a component's signature against `db` and `dbx`. If the signature is in `dbx`, the component is rejected even if it is also in `db`. Revocation wins. This explains why a revoked loader stops working without being removed from the allowed list.

### 1.3 Historical background

The UEFI specification defined these variables so that trust could be managed without firmware updates. Vendors ship platforms with their keys and certificates. Operating system updates deliver revocation entries when a bootloader is found to be vulnerable. This model lets trust change over the life of a device. See [[Firmware-Security]].

### 1.4 Who controls each variable

The Platform Key belongs to the platform owner, which is normally the hardware vendor at purchase and can be changed by the organisation. Changing it is a deliberate transfer of ownership, not a routine setting. The Key Exchange Keys belong to the parties trusted to manage trust: the vendor, the operating system provider, or the organisation. The databases contain entries from many parties. Understanding who controls each variable is essential when a trust dispute arises. An organisation that wants full control must replace both PK and KEK, not just add an entry to `db`.

### 1.5 The role of the GUID suffix

On Linux, each variable file name ends with a GUID. The standard UEFI Global Variable GUID is `8be4df61-93ca-11d2-aa0d-00e098032b8c`. A vendor-specific variable uses a different GUID. When listing variables, matching this GUID confirms you are reading the standard Secure Boot variables. This detail prevents confusion when a system exposes variables with similar names but different GUIDs.

## 2. Technical internals: Variable contents

The flowchart below shows how the variables interact with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Platform Key controls ownership"] --> B["KEK authorised by PK"]
    B --> C["db populated with trusted signatures"]
    B --> D["dbx populated with revoked signatures"]
    C --> E["Firmware reads boot component signature"]
    D --> E
    E --> F{"Signature revoked in dbx"}
    F -->|Yes| G["Reject component"]
    F -->|No| H{"Signature allowed in db"}
    H -->|No| G
    H -->|Yes| I["Execute component"]
```

Firmware checks revocation first, then the allowed list. A revoked signature is rejected regardless of other entries. A signature that is allowed and not revoked leads to execution. See [[Signature-Verification]].

### 2.1 Binary format

Each variable contains a signature list. A signature list has a header with a signature type and an owner GUID, followed by one or more signature entries. Signatures are identified by a hash type, such as SHA-256, and a hash value. Firmware compares the component's signature data with these entries. Understanding the format helps when interpreting a raw dump, though most administrators use tools that present the data in readable form.

### 2.2 Updating dbx

A revocation update is a signed payload containing new `dbx` entries. It is delivered through a firmware update or an operating system update. The update must be signed by a Key Exchange Key. Firmware verifies the signature before applying the change. An attacker who steals a vendor's Key Exchange Key could push a malicious revocation, which is why these keys are high-value targets. A common problem is a device whose firmware has too little NVRAM space to accept the update, so the revocation cannot be stored. See [[UEFI-Variables]].

### 2.3 Entries from multiple sources

A platform commonly contains entries from several owners. Microsoft certificates sign Windows components and the Linux shim. Distribution certificates sign Linux kernels. Organisation certificates may sign custom tools. Each entry carries an owner GUID. When reviewing a platform, group entries by owner to see where trust originates.

### 2.4 Missing variables

If `PK` is absent, the platform is in setup mode and Secure Boot is not enforced. If `db` is missing, no component is allowed. If `dbx` is missing, revocation is not applied. A missing KEK prevents future database updates. Any of these states should be investigated. They can also occur on a machine that was never provisioned with Secure Boot, which is common on older hardware and some virtual machines. They can result from misconfiguration, a failed update, or deliberate tampering.

### 2.5 Provisioning considerations

Organisations that provision their own keys replace vendor entries with their own. This narrows trust but requires maintaining entries for every operating system used in the fleet. A missed certificate can prevent boot. Provisioning should be tested on each hardware model because firmware implementations differ. See [[UEFI-Secure-Boot-Keys]].

### 2.6 Reading a database in practice

Most administrators do not parse raw signature lists. On Windows, `Get-SecureBootUEFI -Name db` returns a byte array that can be saved and compared across devices. On Linux, the files under `/sys/firmware/efi/efivars` provide the same data. The important comparison is equality across devices of the same model: a device whose `db` or `dbx` differs from its peers deserves investigation. Differences can be legitimate after a vendor update, so compare against a current baseline rather than another random device. Differences in `db` may indicate a machine owner key or a third-party loader. Differences in `dbx` usually indicate a missed update. Both become visible only when variables are recorded.

### 2.7 Signature coverage and hash algorithms

Database entries record a hash algorithm, commonly SHA-256. A component signed with a weaker hash may be rejected on newer firmware. Conversely, a dbx entry for one hash algorithm does not necessarily cover the same image signed with another. Keeping both databases consistent with current algorithms is part of maintenance. Review the hash types reported by your tools when investigating a verification failure.

## 3. Security analysis: Database threats

- Revocation bypass. An attacker with a valid KEK could remove a revocation, but KEK private keys should be protected.
- Stale dbx. A device that missed updates still trusts a vulnerable component.
- Broad db entries. A certificate that signs many components increases the impact of a compromise.
- Database corruption. A failed update can leave variables in an inconsistent state.
- Setup mode abuse. A platform without PK accepts arbitrary keys. See [[Secure-Boot-Architecture]].

> [!warning]+ dbx is only useful when current
>
> A revocation database reflects the state at the last successful update. Verify that updates are being applied and that the device has enough storage to accept them.

Root cause: trust is expressed through lists that must be maintained. Detection includes baselining all four variables and monitoring update success. Mitigation includes protected keys, user mode, current revocations, and review of database entries. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Revocation removal | KEK key compromise | Vulnerable loader accepted | Key protection |
| Stale dbx | Missed update | Known-bad component trusted | Update management |
| Broad db entry | Enrollment decision | Excess code accepted | Review entries |
| Setup mode | No PK | Any key accepted | Enforce user mode |

### 3.2 Real-world pattern

A device that fails to boot after a security update is often a device whose `dbx` grew beyond available NVRAM. The update could not be written, and the bootloader was then rejected by a different policy path. The fix requires firmware with more variable storage or a vendor tool to compact entries. This shows that revocation has an operational footprint. See [[Secure-Boot-Troubleshooting]].

### 3.3 Limits of database controls

The databases express trust in code, not in behaviour. They contain no information about what the code does once it runs. A signed bootloader can still contain a bug that an attacker exploits. Trust in the signature and safety of the code are separate questions. A signed component that later proves vulnerable is only addressed when a revocation is issued and applied. There can be a window between discovery and revocation. During that window, the signed component remains accepted. Defence in depth requires other controls, such as measured boot and endpoint monitoring, to cover this gap. See [[Measured-Boot]].

## 4. Practical implementation: Reading the databases

### 4.1 Windows variables

```powershell
# Read the four Secure Boot variables
Get-SecureBootUEFI -Name PK | Format-List
Get-SecureBootUEFI -Name KEK | Format-List
Get-SecureBootUEFI -Name db | Format-List
Get-SecureBootUEFI -Name dbx | Format-List
```

Purpose and options. `Get-SecureBootUEFI` reads each variable by name. Reading needs no elevation. Expected output includes name, GUID, and a byte array. Save the output as a baseline. A common error is an object-not-found message on legacy firmware. See [[Windows-Secure-Boot]].

### 4.2 Linux variables

```bash
# List key variable files
ls /sys/firmware/efi/efivars | grep -E "^(PK|KEK|db|dbx)-"

# Report Secure Boot state
mokutil --sb-state
```

Purpose and options. `ls` lists variable files. `grep` filters the four key variables. No root is needed for listing. Expected output includes four file names with GUID suffixes. An absent `PK` indicates setup mode. See [[Linux-Secure-Boot]].

### 4.3 Verify a component

```bash
# Verify an EFI application against a saved certificate
sbverify --cert /path/to/cert.pem /path/to/bootloader.efi
```

Purpose and options. `sbverify` checks an embedded signature. `--cert` supplies the certificate from `db`. Expected output is a verification result. Use a trusted system for review. See [[Signature-Verification]].

> [!note]+ Safety
>
> Do not modify these variables on a host. Corrupting them can make the device unbootable. Use a lab machine with recovery media.

## 5. Advanced topics: Revocation operations

Revocation is the main ongoing task for these databases. When a bootloader flaw is found, a `dbx` entry is issued. Devices that apply it stop accepting the vulnerable loader. Devices that do not remain exposed. Enterprises should track revocation coverage as a metric, not assume it. Firmware updates often bundle revocations, so applying firmware updates is part of the process.

Key rotation changes the hierarchy. A new Platform Key requires re-signing the Key Exchange Keys. This is done with the vendor's provisioning tools and must be tested carefully. A failed rotation can leave a device with no accepted keys. Perform rotation only with a tested recovery path and a full inventory of affected devices. Plan for recovery media and physical access.

Research topics include automated revocation verification, compact signature formats for constrained NVRAM, and remote reporting of key database state. Each tries to make trust changes visible without relying on manual inspection of binary variables.

### 5.1 Review checklist

Record the four variable values in a baseline. Confirm the platform is in user mode. Confirm revocation updates are current. Group database entries by owner and review unexpected owners. Confirm the device has enough NVRAM to accept future updates. Review the state after firmware updates. Include a check that compares `dbx` contents with the vendor's published revocation set, since update success does not prove the database changed. See [[Firmware-Integrity-Monitoring]].

## Case study: A vulnerable loader still booting after revocation was issued

### Background

A security advisory announced a vulnerability in a widely used third-party bootloader. A revocation entry was published and included in operating system updates. An organisation applied the updates to its fleet and considered the issue resolved.

### What happened

During a later assessment, one laptop was found still booting the vulnerable loader. Investigation showed that the device had missed several firmware updates and had limited NVRAM. The `dbx` variable on that device did not contain the new revocation entry. The operating system update had reported success because it had applied its own checks, but the firmware database was unchanged. The loader remained accepted because its signature was still in `db` and absent from `dbx`.

### Response and lesson

The team read `dbx` with `Get-SecureBootUEFI` and compared it with the expected baseline. They applied a vendor firmware update that included the revocation in a compact form and verified that the new entry appeared. They rebuilt the machine from trusted media because the vulnerable loader might already have been used. They added revocation coverage to their compliance reporting, measuring the actual `dbx` contents rather than update installation. The incident shows that a revocation is only effective when it reaches the firmware database. They also created a standard method for exporting the four variables so assessments could compare them automatically. The method became part of their build verification and their incident response playbook. See [[UEFI-Secure-Boot-Keys]] and [[Secure-Boot-Troubleshooting]].

Auditing the four key variables together is more reliable than checking a single enable flag, because setup mode can coexist with an apparently enabled state.

## Related notes

- [[UEFI-Secure-Boot-Keys]] — the key hierarchy.
- [[Secure-Boot-Architecture]] — verification using these variables.
- [[Signature-Verification]] — how signatures are checked.
- [[UEFI-Variables]] — variable storage and authentication.
- [[Linux-Secure-Boot]] and [[Windows-Secure-Boot]] — OS use.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot key creation and management](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/secure-boot-key-creation-and-management-guidance-using-powershell) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [sbsigntool documentation](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/sbsigntools.git) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
