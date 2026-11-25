---
title: UEFI Secure Boot Keys
aliases:
  - Secure Boot Keys
tags:
  - operating-system-security
  - boot-security
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UEFI Secure Boot Keys

UEFI Secure Boot keys are the cryptographic credentials firmware uses to decide which boot components are trusted. They establish ownership, allow updates to trust databases, and identify allowed and revoked signatures.

> [!info]+ Key idea
>
> Secure Boot is a key management system. The Platform Key establishes ownership, Key Exchange Keys manage databases, and the db and dbx databases decide which signatures are accepted or rejected.

## 1. Fundamentals: The key hierarchy

Secure Boot uses a hierarchy of keys stored as authenticated UEFI variables. The Platform Key sits at the top. It establishes who owns the platform and authorises changes to the Key Exchange Keys. The Key Exchange Keys authorise changes to the signature databases. The signature database `db` lists trusted certificates or signatures. The revocation database `dbx` lists signatures that must be rejected. See [[PK-KEK-db-dbx]].

A component is accepted when its signature is in `db` and not in `dbx`. The revocation check takes precedence. This ordering matters because a compromised certificate may still be listed in `db` while its individual signatures are revoked in `dbx`. This hierarchy lets the platform owner control trust without exposing the private keys used to sign bootloaders. See [[Signature-Verification]].

> [!note]+ Terminology
>
> A "certificate" is a data structure that binds a public key to an identity. A "signature" is a cryptographic value computed with a private key. "Key enrollment" is the process of installing keys into firmware. "Provisioning" means setting up keys for a fleet of devices.

### 1.1 Key types and roles

The table below summarises the key types.

| Key | Variable | Role |
|---|---|---|
| Platform Key | `PK` | Establishes owner, authorises KEK changes |
| Key Exchange Key | `KEK` | Authorises changes to db and dbx |
| Signature database | `db` | Lists trusted signatures or certificates |
| Forbidden database | `dbx` | Lists revoked signatures or certificates |

### 1.2 Why a hierarchy is used

A single key would have to do everything, including authorising updates and verifying bootloaders. Separating roles limits exposure. The Platform Key is used rarely and can be stored offline. Key Exchange Keys are used when databases change. Signing keys used by vendors never need to be in the platform at all; only their public certificates are in `db`. This separation is the core design strength.

### 1.3 Historical background

Early Secure Boot implementations enrolled Microsoft keys by default, which caused concern among users of other operating systems. Distributions responded with a shim bootloader signed by Microsoft and a machine owner key mechanism. Modern systems often include both Microsoft keys and distribution keys. Organisation-specific provisioning can replace them entirely. See [[Linux-Secure-Boot]].

### 1.4 Key formats

The key variables hold binary structures. The `db` database can store whole certificates or individual signatures over a hash of a specific image. A certificate entry trusts anything signed by the corresponding private key, which is flexible but broad. A signature entry trusts one exact image. Signature entries are narrower but require an update for every new image, so most platforms use certificates for routine components. Choosing between them is a trade-off: certificates simplify management but increase the impact of a compromised key. See [[Signature-Verification]].

### 1.5 Key identifiers

Each certificate or signature has an owner GUID. This value identifies who created the entry and helps manage entries from multiple sources. A platform may contain vendor entries, distribution entries, and organisation entries, each with a distinct owner GUID. When reviewing a database, group entries by owner to understand where trust comes from. An unexpected owner GUID is a review trigger.

## 2. Technical internals: Key storage and use

The flowchart below shows the key hierarchy with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Platform Key owner controls platform"] --> B["KEK entries authorised by PK"]
    B --> C["db entries authorised by KEK"]
    B --> D["dbx entries authorised by KEK"]
    C --> E["Bootloader signature checked"]
    D --> F["Revocation checked"]
    E --> G{"Signature in db and not in dbx"}
    F --> G
    G -->|Yes| H["Execute bootloader"]
    G -->|No| I["Reject bootloader"]
    H --> J["Kernel verification continues"]
```

The Platform Key authorises Key Exchange Keys. Those authorise both databases. Firmware checks the bootloader against `db` and `dbx`. A signature that is allowed and not revoked leads to execution. A failure rejects the component. See [[Secure-Boot-Architecture]].

### 2.1 Authenticated variables

All four key variables are authenticated, meaning a write requires a valid signature with the correct key. Changing `PK` requires the current Platform Key. Changing `KEK` requires the Platform Key. Changing `db` or `dbx` requires a Key Exchange Key. This prevents an attacker with operating system privileges from adding a key. Some firmware also requires physical presence for changes. See [[UEFI-Variables]].

### 2.2 Setup mode and enrolled keys

When no Platform Key is enrolled, the platform is in setup mode and keys can be enrolled freely. Once a Platform Key is present, the platform enters user mode and changes require signatures. Enrolling keys is a one-time or infrequent operation that should be done in a controlled environment. Leaving a device in setup mode after provisioning is a common error. See [[Secure-Boot-Troubleshooting]].

### 2.3 Machine owner keys

Linux systems using shim support machine owner keys. A machine owner key is enrolled through a user-space tool and requires confirmation at the console. Once enrolled, shim trusts kernels or modules signed by that key. This lets users run custom kernels without disabling Secure Boot. The trade-off is that a broader trust set increases risk. See [[Linux-Secure-Boot]].

### 2.4 Revocation updates

When a signing key is compromised or a bootloader has a serious flaw, its signature is added to `dbx`. The update is signed by a Key Exchange Key and delivered by firmware or operating system updates. A revoked component stops booting even if it is still in `db`. Keeping revocations current is part of key management. See [[PK-KEK-db-dbx]].

### 2.5 Key storage and protection

The private keys are the real secret in this system. Public keys and certificates in firmware are not secret and can be read by anyone. Security depends entirely on keeping the corresponding private keys protected. Private keys should never be stored on the devices they protect. Organisation-owned Platform and Key Exchange Keys belong in a hardware security module or an offline protected store. Access should require multiple people. A leaked signing key lets an attacker sign malicious boot components that firmware will accept. See [[Boot-Hardening]].

### 2.6 Offline verification with sbverify

A signed EFI application can be checked without booting the platform. The `sbverify` tool reads the signature embedded in the file and verifies it with a supplied certificate. This is useful when reviewing a firmware image or an EFI application from an untrusted machine. Run it on a trusted system. A successful result confirms that the file was signed by the matching private key. It does not prove the code is safe. See [[Signature-Verification]].

### 2.7 Interaction with firmware updates

Some firmware updates reset key variables to vendor defaults. This can remove organisation keys and broaden trust without an administrator noticing. After every firmware update, read all four variables and compare them to the baseline. If the update changed keys, re-provision them through the documented process. This step belongs in the update checklist, not as an afterthought. See [[Firmware-Security]].

## 3. Security analysis: Key threats

- Key compromise. A leaked private key defeats verification. Revocation and re-provisioning are the response.
- Weak enrollment. Enrolling keys without physical presence allows remote attackers to add trust.
- Setup mode left open. Any key can be added, so verification is meaningless.
- Stale revocations. An old `dbx` permits vulnerable signed components.
- Overly broad trust. Enrolling a general-purpose certificate accepts more code than intended.
- Vendor key problems. A vendor key that signs many components increases the impact of a compromise.

> [!warning]+ Trust follows the keys, not the flag
>
> A system can report Secure Boot enabled while having weak keys or being in setup mode. Audit the key hierarchy, not just the enabled state.

Root cause: verification depends on keys, so key management is the real security task. Detection includes baselining all four variables and monitoring revocation updates. Mitigation includes hardware-protected private keys, physical presence for enrollment, user mode, and current revocations. See [[Firmware-Integrity-Monitoring]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Platform Key compromise | Access to private key | Full trust takeover | Offline storage and rotation |
| Setup mode open | Enrollment state | Any key accepted | Enforce user mode |
| Stale dbx | Missed updates | Vulnerable loaders accepted | Update management |
| Broad certificate | Enrollment decision | Excess code trusted | Review enrollment |

### 3.2 Real-world pattern

A recurring incident involves a development certificate enrolled on a production device and never removed. An attacker finds a loader signed with that certificate and uses it to bypass Secure Boot. The fix involves removing the certificate, applying revocations, and reviewing enrollment procedures. The lesson is that every enrolled key is a permanent trust decision until explicitly revoked. See [[PK-KEK-db-dbx]].

### 3.3 Common errors in key management

Three errors recur. The first is enrolling a key without documenting who requested it and why. The second is assuming that a removed certificate is no longer trusted when it remains in `dbx` entries or backup images. The third is failing to include key state in incident response, so a compromised machine is rebuilt with the same weak keys. Each error extends the life of a trust problem. Keep an enrollment register and review it alongside the boot baseline.

## 4. Practical implementation: Inspecting keys

### 4.1 Linux key inspection

```bash
# List Secure Boot related variables
ls /sys/firmware/efi/efivars | grep -E "PK-|KEK-|db-|dbx-"

# Show Secure Boot state
mokutil --sb-state
```

Purpose and options. `ls` lists variable files with their GUID suffixes. `grep` filters for key variables. `mokutil` reports state. No root is needed for listing. Expected output includes `PK`, `KEK`, `db`, and `dbx` files and an enabled or disabled state. Missing files indicate setup mode or firmware that does not expose them. Confirm with `mokutil --sb-state` before drawing conclusions. See [[Kernel-Loading]].

### 4.2 Windows key inspection

```powershell
# Read each Secure Boot variable
Get-SecureBootUEFI -Name PK | Format-List
Get-SecureBootUEFI -Name KEK | Format-List
Get-SecureBootUEFI -Name db | Format-List
Get-SecureBootUEFI -Name dbx | Format-List
```

Purpose and options. `Get-SecureBootUEFI` reads variables by name. Reading needs no elevation. Expected output includes byte arrays for each variable. Keeping a copy of these values as a baseline lets you detect changes. A common error is an object-not-found message on legacy BIOS systems. See [[Windows-Secure-Boot]].

### 4.3 Enrollment caution

```bash
# Show machine owner keys enrolled through shim
mokutil --list-enrolled
```

Purpose and options. `mokutil --list-enrolled` lists enrolled machine owner keys. No root is needed. Expected output is a list of certificates. Review for unexpected entries. Do not enroll keys on a host without a documented reason and recovery plan. See [[Linux-Secure-Boot]].

> [!note]+ Safety
>
> Never delete or replace key variables on a host. A mistake can make the system unbootable with no simple recovery. Use a lab machine for key experiments.

## 5. Advanced topics: Fleet provisioning

Large organisations provision their own keys. The process begins with generating a Platform Key and Key Exchange Keys in a protected environment. A firmware tool enrols the keys and switches the device to user mode. Vendor and distribution certificates are added to `db` as needed. The old vendor keys may be removed to narrow trust. Each step must be tested on a pilot device because firmware behaviour varies.

Key rotation is difficult. Changing the Platform Key requires the current key and must be done while the device is running trusted firmware. A failed rotation can leave a device with no accepted bootloader. Recovery may require a vendor service tool. Plan rotation with recovery media and a tested procedure.

Research topics include automated key provisioning, secure storage of private keys in hardware modules, and attestation of key state. Each reduces the operational risk of managing keys at scale.

### 5.1 Operational checklist

Record all four key variables in a baseline per device model. Verify that devices are in user mode. Confirm that revocation updates are applied. Review machine owner keys where Linux shim is used. Protect private keys offline with multi-person control. Test enrollment and recovery on a lab device. Keep an enrollment register that records the key, the requester, the date, and the reason. Review it when an incident occurs. See [[Boot-Hardening]].

## Case study: A provisioning error that locked out devices

### Background

An organisation decided to replace vendor keys with its own Platform Key and Key Exchange Keys on a fleet of laptops. The goal was to control exactly which bootloaders could run. The provisioning tool was tested on one laptop and then applied to the fleet.

### What happened

The test laptop had been left in setup mode, so enrollment succeeded. Several fleet devices had already been switched to user mode with vendor keys, and the tool did not handle that state. Those devices rejected the new keys and would not boot any operating system. The vendor's recovery procedure required a service tool that was not available on site, so the devices had to be returned.

### Response and lesson

The organisation paused the rollout, restored the affected devices through the vendor, and rewrote the provisioning tool to detect the current state. It added a verification step that reads `PK`, `KEK`, `db`, and `dbx` after enrollment. It also tested on devices in each possible starting state. The incident shows that key provisioning is a destructive operation that must treat state carefully. The security benefit of custom keys is only realised after a flawless rollout. The team also discovered that their inventory lacked the current key state, so they could not tell which devices had been affected until each one was examined. They added key state to asset records and required a post-change verification step in every future rollout. See [[Secure-Boot-Troubleshooting]] and [[UEFI-Variables]].

Every enrolled key is a trust decision that should be documented, justified, and reviewed periodically.

Private keys used for platform ownership belong in protected storage, not on the devices they govern.

## Related notes

- [[PK-KEK-db-dbx]] — the databases in detail.
- [[Secure-Boot-Architecture]] — where keys fit.
- [[Signature-Verification]] — how signatures are checked.
- [[Linux-Secure-Boot]] — machine owner keys.
- [[Windows-Secure-Boot]] — Microsoft key management.
- [[Boot-Hardening]] — key protection.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot key management](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/secure-boot-key-creation-and-management-guidance-using-powershell) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [mokutil manual](https://www.man7.org/linux/man-pages/man1/mokutil.1.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
