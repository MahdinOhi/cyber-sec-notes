---
title: Driver Signing on Windows
aliases:
  - Windows Driver Signature Enforcement
tags:
  - operating-system-security
  - windows-security
  - boot-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Driver Signing on Windows

> [!info]+ Key idea
> Driver signing requires kernel-mode drivers to carry a valid digital signature before Windows loads them, reducing the risk that malware or untested code enters the shared kernel address space.

## 1. Fundamentals

Device drivers run in kernel mode. They share one address space with the kernel and with every other driver. A malicious or buggy driver can read and write anything. Windows therefore restricts which drivers may load.

Driver signing is the requirement that a driver binary carry a digital signature from a trusted authority. The signature proves that the binary has not changed since it was signed and identifies the signer. Windows checks the signature before loading the driver.

64-bit Windows editions enforce signature requirements by default. Test signing mode can relax the requirement for development, but it is not appropriate for production. Secure Boot and Hypervisor-Protected Code Integrity strengthen the policy further.

Signatures do not prove that a driver is safe. A signed driver can contain vulnerabilities, and a compromised vendor can sign malicious code. Signing establishes provenance and integrity, not correctness.

> [!note]+ Shared kernel trust
> There is no isolation between drivers in kernel mode. One weak driver compromises the whole system. This is why driver inventory matters as much as signature checking.

## 2. Technical Internals

Kernel-mode code signing policy defines what Windows accepts. On 64-bit systems, drivers must be signed with a certificate that chains to a trusted root. Cross-signing was historically used to allow drivers signed with older tools. Modern policy prefers signing through the Windows Hardware Developer Program.

The loader checks the signature when the driver image is mapped. It verifies the certificate chain, the signature hash and any timestamp. A timestamp allows a signature to remain valid after the signing certificate expires.

Hypervisor-Protected Code Integrity, shortened to HVCI, validates kernel code from a virtualization-based security environment. It checks code integrity at load time and can block code that the normal kernel might accept. HVCI is also called Memory Integrity in the Windows interface. It requires compatible hardware and drivers.

Secure Boot contributes by verifying boot-critical drivers during startup. The dbx revocation database can block drivers known to be vulnerable or malicious. Microsoft uses this mechanism to retire insecure signed components.

The vulnerable driver blocklist is another layer. It identifies signed drivers that are commonly abused in attacks, such as drivers with broad memory read and write IOCTLs. Windows blocks or warns about these drivers even when their signatures are valid. Attackers respond by using lesser-known vulnerable drivers.

Test signing mode allows unsigned drivers by setting a boot configuration flag. It requires administrative privilege and a reboot. It weakens the system and should be used only in a development lab.

```mermaid
flowchart TD
    A["Driver load requested"] --> B["Loader reads driver image"]
    B --> C["Signature chain verified"]
    C --> D{"Signature valid"}
    D --> E["Load rejected"]
    D --> F{"Revoked or blocklisted"}
    F --> E
    F --> G{"HVCI enabled"}
    G --> H["Code integrity validated in isolated environment"]
    G --> I["Driver mapped into kernel"]
    H --> J{"Validation passed"}
    J --> E
    J --> I
```

The diagram shows several gates. A valid signature is necessary but not sufficient when revocation and HVCI are active.

## 3. Security Analysis

Driver signing substantially raises the bar for kernel malware. An attacker cannot simply compile a driver and load it on a protected 64-bit system. They must steal a valid certificate, abuse a signed vulnerable driver, or exploit a kernel bug directly.

The main weakness is the abundance of signed vulnerable drivers. Many hardware utilities expose broad IOCTL interfaces. Attackers bring their own vulnerable driver, install it, then use its IOCTLs to read and write kernel memory. This bypasses signature policy because the driver is validly signed. The vulnerable driver blocklist and HVCI reduce this attack surface.

A second weakness is certificate theft. A stolen code-signing certificate can sign malicious drivers. Certificate revocation and hardware security modules reduce this risk. Organizations should protect signing keys carefully.

A third weakness is compatibility pressure. Some legacy hardware requires old drivers. Administrators sometimes disable signature enforcement or HVCI to support them, which removes protection for the whole system.

> [!warning]+ Signed does not mean safe
> A valid signature proves origin and integrity. It says nothing about the presence of vulnerabilities. Review and remove unnecessary drivers.

## 4. Practical Implementation

These commands inspect driver state. They are read-only.

```powershell
Get-CimInstance Win32_SystemDriver | Where-Object { $_.State -eq 'Running' } |
    Select-Object Name, PathName, State
```

Get-CimInstance queries the system driver class. Where-Object keeps running drivers. Select-Object prints names and image paths. This is the driver inventory. Review unfamiliar entries.

```powershell
driverquery /FO LIST /V
```

The driverquery command lists drivers. FO LIST selects list output and V requests verbose details such as description and link date. Output is long, so filter it with Select-String. Read only.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\CI\Config' -ErrorAction SilentlyContinue |
    Select-Object VulnerableDriverBlocklistEnable
```

Get-ItemProperty reads the code integrity configuration. ErrorAction handles a missing key. Select-Object prints the blocklist setting. Read only.

```powershell
Confirm-SecureBootUEFI
```

Confirm-SecureBootUEFI reports Secure Boot state, which affects boot driver verification. No parameters are used.

```powershell
Get-Command Get-CimInstance -Syntax
```

Get-Command prints syntax for Get-CimInstance to confirm parameters before scripting.

> [!important]+ No driver changes
> Do not install, remove or change driver load behaviour in this exercise. A bad driver change can crash the machine or prevent boot.

## 5. Advanced Topics

Hypervisor-Protected Code Integrity requires drivers to be compatible with virtualization-based security. Some old drivers perform operations that HVCI blocks. Microsoft provides a compatibility check tool to identify issues before enabling Memory Integrity.

Kernel-mode code integrity also protects against code modification after load. It validates that kernel pages match their signed images. A driver that tries to patch kernel code is blocked.

Attackers use BYOVD, short for bring your own vulnerable driver, as a precursor to disabling security agents. The driver provides a generic read and write primitive. Detection focuses on driver load events and on known vulnerable driver hashes. [[Sysmon-OS]] can collect driver load events with the right configuration.

For defenders, driver control belongs in the baseline. Remove unused software that installs drivers, enable HVCI where compatible, keep the vulnerable driver blocklist active, and monitor driver inventory changes.

## 6. Driver Load Worked Example

An administrator installs a hardware monitoring utility. The installer copies a kernel driver into System32\drivers and creates a service entry. At the next boot the Service Control Manager requests driver load. The kernel loader reads the image and verifies its signature chain against trusted roots. A valid signature with a timestamp is accepted even if the signing certificate has since expired.

Secure Boot adds a boot-time check for drivers required early in startup. A boot driver whose hash appears in the revocation database is rejected before the kernel starts. This is how Microsoft retires components that were once trusted but are now known to be unsafe.

With HVCI enabled, the driver faces an additional check from the isolated environment. Code integrity validates that the image matches its signed content and that the driver does not perform prohibited operations. A driver that writes to executable kernel memory is rejected. This stops some rootkit techniques that would otherwise succeed with a valid signature.

The vulnerable driver blocklist is a separate policy. A driver may have a valid signature and still be blocked because it is known to expose dangerous IOCTLs. The blocklist is updated through Windows Update. An attacker who brings a signed vulnerable driver therefore faces a policy decision rather than only a signature check.

Test signing mode short-circuits these gates. Setting the boot configuration flag allows unsigned drivers to load. It requires administrative privilege and a reboot. It is appropriate only on a development machine that is disconnected from production networks.

## 7. Inventory and Troubleshooting

List running drivers with Get-CimInstance Win32_SystemDriver and review unfamiliar paths. A driver loaded from a user-writable directory is a strong indicator of abuse, because legitimate drivers normally install under System32\drivers. Compare the driver list before and after software installations.

When a driver fails to load, check the signature, the revocation state and HVCI compatibility in that order. The System log usually records a code integrity event with a status code. Avoid disabling signature enforcement to resolve the issue. Update or remove the driver instead.

> [!warning]+ Signed does not mean trusted
> A valid signature proves that the binary was signed by the named publisher. It does not prove that the driver is free of dangerous functionality.

## Summary

Driver signing requires a valid signature before kernel drivers load. Secure Boot, HVCI and the vulnerable driver blocklist add further gates. Signing proves origin, not safety, and signed vulnerable drivers remain a major attack path.

## Cross-Links

- [[Kernel-Mode-and-User-Mode-Windows]] explains shared kernel privilege.
- [[Secure-Boot-Windows-OS]] verifies boot drivers.
- [[Credential-Guard]] shares virtualization-based security.
- [[Windows-Defender-Architecture-OS]] hosts complementary protections.

## References

- [Kernel-mode code signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/kernel-mode-code-signing-policy) — Microsoft. 2026. Accessed 2026-11-25.
- [HVCI and driver compatibility](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity) — Microsoft. 2026. Accessed 2026-11-25.
- [Vulnerable driver blocklist](https://learn.microsoft.com/en-us/windows/security/threat-protection/intelligence/driver-blocklist) — Microsoft. 2026. Accessed 2026-11-25.
- [Driver signing guidelines](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
