---
title: Firmware Persistence
aliases:
  - Firmware-Level Persistence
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

# Firmware Persistence

Firmware persistence means malware lives in firmware rather than on a disk. It runs before the operating system and survives reinstallation, disk replacement, and most endpoint defenses. This makes it one of the most persistent threat categories. This note covers the topic defensively.

> [!info]+ Key idea
>
> Malware in firmware is below the operating system in the trust chain. It cannot be removed by reinstalling the OS. Detection needs firmware measurement and verification; recovery needs a trusted reflash.

## 1. Fundamentals: Why firmware persistence is different

Software on a disk can be removed by reformatting or reinstalling. Firmware is stored in flash memory on the motherboard or on expansion cards. It is not part of the operating system's file system, so file-based tools cannot see or remove it. Malware written to firmware remains after the disk is replaced or reformatted. Recovery must target the firmware itself. See [[Firmware-Security]].

Firmware runs first after reset, before any software defense can be active. It performs hardware checks and starts the bootloader. Malware in this position can modify the boot chain or capture secrets during startup, including disk encryption passphrases. It runs before every operating system control, including security agents and access checks. A reinstalled operating system inherits the same hostile starting environment. This makes it more powerful than malware that starts after the kernel. See [[CPU-Reset-State]] and [[Root-of-Trust]].

> [!note]+ Terminology
>
> "Flash memory" is rewritable non-volatile memory. "Reflash" means writing a new firmware image. "Boot block" is the first code executed. "Option ROM" is firmware on an expansion card. "Management controller" is a separate processor with its own firmware.

### 1.1 Where firmware malware can live

Potential locations include the system firmware chip, the boot block, option ROMs on expansion cards, peripheral device firmware, and management controllers. Each runs at a different point and has different privileges. Understanding where malware lives determines how it is detected and removed. System firmware is the most powerful because it controls the whole boot. Peripheral firmware affects only the device it belongs to but can still run early. See [[BIOS]] and [[UEFI]].

### 1.2 Historical background

Early firmware had no update verification. Attackers demonstrated that firmware could be rewritten with malicious code. Vendors responded with signed updates, write protection, and hardware roots of trust. These defenses reduced but did not eliminate the risk, because implementations vary and old hardware remains in use. See [[Firmware-Security]].

### 1.3 Defensive scope

This note explains the mechanism conceptually so defenders can detect and recover from it. A defender does not need to build firmware malware to defend against it, but does need to understand where it hides. It does not provide instructions for creating firmware malware. All procedures are for authorised systems and labs. They assume proper authority and a documented change process. See [[Boot-Hardening]].

## 2. Technical internals: How persistence works

The flowchart below shows the firmware persistence path with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Attacker gains firmware write access"] --> B["Write modified firmware image"]
    B --> C["Malware stored in flash"]
    C --> D["Machine reboots"]
    D --> E["Firmware runs malware before OS"]
    E --> F["Boot chain modified or secrets captured"]
    F --> G["OS reinstallation leaves malware"]
    G --> H["Next boot repeats the cycle"]
```

An attacker writes a modified firmware image. The malware runs at every boot before the operating system. It can then modify later boot components or capture secrets as they are entered. Reinstalling the OS leaves it in place. See [[Firmware-Integrity-Monitoring]].

### 2.1 Update abuse

Many systems accept firmware updates through a vendor utility. If the update is not signed or the utility can be abused, an attacker can write arbitrary firmware. Signed updates and verification prevent this path. A device that accepts unsigned firmware must be treated as high risk. See [[Signature-Verification]].

### 2.2 Option ROM persistence

An expansion card can contain firmware that runs during boot. A malicious option ROM can persist with the card even if the system firmware is clean. Secure Boot can verify option ROM signatures on some platforms, but support varies. Removing unnecessary cards reduces this surface. See [[BIOS]].

### 2.3 Management controller persistence

A management controller runs its own firmware and has network access independent of the operating system. Malware there can persist and operate out of band, meaning it does not depend on the host operating system being compromised. This makes the persistence independent of host security controls. Keeping controller firmware updated and isolating its network interface are important defenses. See [[Firmware-Security]].

### 2.4 Detection signals

Signals include firmware versions that do not match inventory, measurement values that differ from a baseline, unexpected boot behaviour, and recovery prompts without explanation. No single signal proves firmware malware. Combine version checks, measurement comparison, and investigation of unexplained reinfection. See [[Firmware-Integrity-Monitoring]].

### 2.5 Hardware roots of trust

Boot Guard and Platform Secure Processor verify the first firmware code before the main CPU runs it. A verified root can prevent unsigned firmware from executing. This is the strongest defense against firmware persistence because it acts before the main CPU runs any firmware code. See [[Root-of-Trust]].

## 3. Security analysis: Defensive model

- Prevent unauthorized writes with signed updates, write protection, and hardware verification of the first code.
- Verify the first firmware with a hardware root of trust.
- Record firmware measurements in the TPM.
- Compare firmware versions and measurements with a baseline.
- Recover with a verified vendor reflash using a clean, signed image. See [[Boot-Hardening]].

> [!warning]+ Reinstalling the operating system does not remove firmware malware
>
> If the boot chain keeps becoming infected after reinstallation, suspect firmware. Recover with a verified firmware image and replace hardware if reflash fails.

### 3.1 Threat summary

| Location | Prerequisite | Detection | Recovery |
|---|---|---|---|
| System firmware | Flash write access | Firmware measurement baseline | Verified reflash |
| Option ROM | Card firmware write | Hardware inventory and measurement | Replace or reflash card |
| Management controller | Network or physical access | Controller version audit | Verified controller reflash |
| Peripheral firmware | Device write access | Device inventory | Replace device |

### 3.2 Real-world pattern

A machine is repeatedly reinfected after reimaging, with the same behaviour each time. Standard endpoint scans after each reimage find nothing. Investigators find that firmware is an older version with a known vulnerability. They reflash with a verified vendor image and the reinfections stop. The case confirms that the persistence was below the operating system. The same checks should then be applied to other machines of the same model. See [[Bootkits]].

## 4. Practical implementation: Inspecting firmware state

### 4.1 Linux firmware version

```bash
# Show firmware version and vendor
sudo dmidecode -t 0

# Check fwupd for update-capable devices
fwupdmgr get-devices 2>/dev/null | head -40
```

Purpose and options. `dmidecode -t 0` reports BIOS information. `fwupdmgr get-devices` lists devices with firmware details. Root is needed for DMI. Expected output includes vendor, version, and release date. Compare with vendor releases on a regular schedule. An unexpected older version is a review trigger. A common error is an empty fwupd list on unsupported hardware. Compare DMI output with the vendor's release history instead. Record the result in the asset inventory. See [[Firmware-Security]].

### 4.2 Windows firmware version

```powershell
# Report firmware details
Get-ComputerInfo -Property BiosVersion, BiosManufacturer, BiosReleaseDate
```

Purpose and options. `Get-ComputerInfo` reports firmware version and date. Reading needs no elevation. Expected output is a small table. An unexpected version is a review trigger. Record the value so later changes can be compared. See [[Firmware-Integrity-Monitoring]].

### 4.3 Measurement evidence

```bash
# Read PCR values that may reflect firmware
tpm2_pcrread sha256:0
```

Purpose and options. `tpm2_pcrread` reads PCR 0, commonly used for firmware. Root or `tss` membership may be needed. Expected output is a hexadecimal digest. Compare with a per-model baseline captured from a trusted device of the same hardware and firmware version. See [[Platform-Configuration-Registers]].

> [!note]+ Safety
>
> Do not reflash firmware on a host for inspection or experimentation. Reflashing is destructive if interrupted and can leave the device unusable. Use a lab machine with recovery options.

## 5. Advanced topics: Supply chain and recovery

Firmware can be modified before a device reaches the user, either by an attacker in the supply chain or by a vendor with compromised processes. Supply chain security includes verifying firmware at receipt and comparing with vendor images. Large organisations include firmware checks in provisioning. They compare the received version and measurements with a trusted reference. See [[Root-of-Trust]].

Recovery requires a verified image and a controlled process. Interruptions during a reflash can brick the device, which means it will no longer start. Power stability is essential. Keep recovery media and follow the vendor procedure exactly. Test the procedure on a lab device before an incident. After reflash, verify version and measurements against the trusted baseline. If the device will not reflash cleanly, replace the hardware. See [[Secure-Boot-Troubleshooting]].

Research topics include firmware fuzzing, formal verification of boot blocks, and hardware attestation of firmware state. See [[Firmware-Integrity-Monitoring]].

### 5.1 Review checklist

Record firmware versions per hardware model at provisioning time. Confirm signed update settings. Confirm hardware root of trust is enabled. Record firmware PCR values. Include management controllers in firmware inventory. Apply firmware updates through a verified process. See [[Boot-Hardening]].

## More depth: Firmware threat surface in detail

### 5.2 System firmware regions

System firmware flash is often divided into regions. The boot block runs first and is usually small and write-protected. Its small size makes it easier to verify. The main firmware contains the full implementation. A descriptor region defines access rules for the other regions. Misconfigured rules can allow writes that should have been blocked. Some platforms also have a management engine region that runs its own firmware. An attacker who can write to any region may persist at that layer. An attacker who can write to any region may persist. Write protection and hardware verification focus on the boot block because it runs first. A protected boot block can load a clean image even if the main region is damaged. Other regions still need signed updates. See [[BIOS]].

### 5.3 Update verification

A signed firmware update proves that the image came from the vendor. The verification key is stored in hardware or a protected region. An attacker without the private key cannot produce a valid image. Protecting that private key is therefore essential. Some systems also enforce anti-rollback by storing a version counter, so an older vulnerable image cannot be reinstalled. Both mechanisms matter: signing proves origin, and anti-rollback prevents a known-bad version from returning. See [[Signature-Verification]].

### 5.4 Peripheral and option ROM firmware

Devices such as network cards, storage controllers, and USB peripherals contain firmware. Some of it executes during boot as an option ROM. Verification of option ROMs is inconsistent across platforms. An attacker with access to a device's firmware update mechanism may persist there. Keeping device firmware current and removing unused hardware reduces the surface. Inventory the devices present in each machine so an unexpected card is noticed. See [[POST]].

### 5.5 Management controllers

Management controllers provide remote administration. They run independently of the main CPU and operating system, with their own network interface in some designs. A compromised controller can observe and influence the host below the operating system. Isolate the management network, change default credentials, and apply firmware updates. Where the feature is not needed, disable it. See [[Firmware-Security]].

### 5.6 Measurement as evidence

Firmware measurements recorded in PCRs are hard for software to forge. A baseline built from a trusted device lets a verifier detect a change. The measurement log can identify which component changed. This is the main detection method for firmware persistence because endpoint agents cannot inspect firmware directly. The verifier should run outside the machine being checked. See [[TPM-Measurements]].

### 5.7 Recovery constraints

Reflashing firmware carries risk. An interruption can leave the device unusable. Some platforms have a backup image and can recover automatically. Others require a physical programmer. Plan recovery before an incident: confirm the vendor image, verify its signature, prepare recovery media, and test on a lab device. See [[Secure-Boot-Troubleshooting]].

### 5.8 Common misconceptions

A common misconception is that firmware malware can be removed by antivirus. It cannot; antivirus runs after firmware and cannot see it. Another is that Secure Boot covers firmware. Secure Boot verifies bootloaders, not the firmware that implements it. Firmware protection needs separate mechanisms such as signed updates and hardware roots of trust. A third is that replacing the disk removes firmware persistence. It does not because the malware is stored on the motherboard or another device. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Record firmware versions for every hardware model. Confirm signed update enforcement. Confirm hardware root of trust is active.  Include option ROMs and management controllers in inventory. Verify firmware after updates. Investigate unexplained reinfection as a possible firmware issue. Repeat reinfection after a clean rebuild is the strongest practical signal. See [[Boot-Hardening]].

## Case study: Reinfection traced to firmware

### Background

A workstation was reimaged several times after malware was found. Each time the malware returned within days. Endpoint tools after each reimage reported a clean system.

### What happened

Investigators compared firmware measurements with a baseline for the same model. PCR 0 differed. They also found that the firmware version was older than the vendor release and had a known vulnerability. They concluded that firmware had been modified and used as the persistence mechanism. Disk reimaging had never touched the infected component.

### Response and lesson

The team reflashed the firmware with a verified vendor image from trusted media, then rebuilt the operating system. The reinfections stopped. They added firmware version and PCR 0 to their build baseline and enabled hardware root of trust. They also added management controller firmware to the same inventory. A follow-up review found that the controller had been the likely entry point. The incident shows that persistence below the operating system requires a response below the operating system. See [[Bootkits]] and [[Firmware-Security]].

When reinfection continues after a clean rebuild, suspect firmware rather than the operating system and compare measurements with a trusted image.

Hardware roots of trust and signed updates address the class of threat that survives disk replacement.

## Related notes

- [[Firmware-Security]] — protecting firmware.
- [[Bootkits]] — boot chain malware.
- [[Root-of-Trust]] — hardware verification.
- [[Firmware-Integrity-Monitoring]] — detection.
- [[Measured-Boot]] — recording firmware.
- [[Boot-Hardening]] — defenses.

## References

- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [MITRE ATT&CK: Firmware Persistence](https://attack.mitre.org/techniques/T1542/002/) — MITRE. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [fwupd documentation](https://fwupd.org/) — fwupd Project. Accessed 2026-11-25.
- [Microsoft Learn: TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
