---
title: Credential Guard
aliases:
  - Windows Credential Guard
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Credential Guard

> [!info]+ Key idea
> Credential Guard uses virtualization-based security to move derived credentials out of normal LSASS memory into an isolated process, blocking classic credential dumping and pass-the-hash attacks.

## 1. Fundamentals

Credential Guard is a Windows security feature that protects authentication secrets. It relies on virtualization-based security, shortened to VBS. VBS uses the processor's virtualization extensions to create an isolated region that the normal operating system kernel cannot read directly.

Without Credential Guard, LSASS holds NTLM hashes, Kerberos tickets and other secrets in ordinary system memory. A process that obtains a handle with sufficient rights, or a driver that reads physical memory, can extract them. Those secrets enable pass-the-hash and pass-the-ticket attacks across the network.

With Credential Guard enabled, those secrets are stored in a separate isolated process named LsaIso.exe. Normal LSASS delegates authentication operations to it through a protected channel. A dump of normal LSASS no longer yields the long-lived secrets that attackers want.

Credential Guard protects derived credentials, not the plaintext password typed at logon. Winlogon and credential providers still handle the initial input on the secure desktop. The protection applies to what LSASS caches afterward.

Requirements include a 64-bit processor with virtualization extensions, UEFI firmware with Secure Boot, and a supported Windows edition. Some configurations require TPM. See [[Secure-Boot-Windows-OS]] and [[TPM-Integration-Windows]].

> [!note]+ Isolation, not encryption alone
> Credential Guard does not simply encrypt secrets with a key that LSASS holds. It places them in a different trust domain that normal kernel code cannot access.

## 2. Technical Internals

Virtualization-based security starts a small secure kernel under the hypervisor. The normal Windows kernel runs in a separate virtual trust level. Memory belonging to the secure level is protected by the processor's virtualization hardware. Even a compromised normal kernel cannot read it.

Credential Guard runs LsaIso.exe in the isolated user mode environment. When LSASS needs an authentication operation involving a protected secret, it sends a request through an ALPC channel that is restricted to the isolated environment. The isolated process performs the operation and returns only the necessary result.

The secrets protected include NTLM hashes used for single sign-on, Kerberos ticket-granting tickets and credentials derived from smart cards or Windows Hello. They are not written to the normal LSASS address space.

Credential Guard has two modes. Standard Credential Guard uses virtualization-based security without UEFI lock. It can be disabled through registry or boot configuration by an administrator, which is convenient for troubleshooting but weaker. UEFI lock writes the setting to a UEFI variable, so disabling requires physical or administrative access to firmware configuration and often a reboot with a physically present user.

A related feature is Hypervisor-Protected Code Integrity, which validates kernel code from the isolated environment. It is often enabled with Credential Guard and is covered in [[Driver-Signing]].

```mermaid
flowchart TD
    A["User logs on"] --> B["Winlogon collects credentials"]
    B --> C["Normal LSASS receives request"]
    C --> D["Request sent to isolated LsaIso"]
    D --> E["Secrets stored in isolated memory"]
    E --> F["Protected operation performed"]
    F --> G["Result returned to normal LSASS"]
    G --> H["Token created for user"]
    I["Credential dump of normal LSASS"] --> J["No long-lived secrets found"]
```

The diagram separates the normal and isolated worlds. The attacker path at the bottom shows why dumping normal LSASS fails to obtain the protected material.

## 3. Security Analysis

Credential Guard is one of the strongest defences against credential theft on Windows. It directly removes the secrets that pass-the-hash and pass-the-ticket attacks need. Combined with LSA protection, it covers both user-mode handle access and kernel-mode memory reading for a large class of attacks.

The main limitation is that it does not protect credentials at the moment of entry. Keyloggers, fake login interfaces and phishing can still capture a password before it reaches LSASS. Use phishing-resistant authentication such as smart cards or FIDO2 keys where possible.

A second limitation is that it does not stop token theft. An attacker who steals a complete access token from a process can still use it locally. Credential Guard protects secrets, not every authorization structure. See [[Windows-Access-Tokens-Sec]].

A third limitation is hardware and compatibility. Some drivers are not compatible with virtualization-based security. Older processors lack the required extensions. Enabling the feature without testing can affect performance or boot behaviour.

> [!warning+] Verify before trusting
> Always verify that Credential Guard is actually running. A configured but inactive feature provides no protection. Check the runtime status with the commands below.

## 4. Practical Implementation

These commands check Credential Guard state. They are read-only.

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard |
    Select-Object VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
```

Get-CimInstance queries the DeviceGuard class in a specific namespace. The Namespace parameter selects the WMI namespace. Select-Object prints VBS status and the configured and running security services. A running value that includes Credential Guard indicates active protection. Read only.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LsaCfgFlags'
```

Get-ItemProperty reads the Credential Guard configuration value. A value of 1 enables with UEFI lock and 2 enables without lock. A missing value means not configured. Read only.

```powershell
Get-Process -Name LsaIso -ErrorAction SilentlyContinue | Select-Object Id, ProcessName, StartTime
```

Get-Process selects the isolated LSA process. ErrorAction handles the case where it is not running. Select-Object prints basic metadata. Presence of this process is strong evidence that Credential Guard is active.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, OsBuildNumber, HyperVisorPresent
```

Get-ComputerInfo reads system facts. Select-Object prints edition, build and whether a hypervisor is present. VBS requires a hypervisor, which may be the Windows hypervisor rather than a third-party product.

```powershell
Get-Command Get-CimInstance -Syntax
```

Get-Command prints syntax for Get-CimInstance so you can confirm Namespace and ClassName parameters.

```powershell
msinfo32
```

The msinfo32 command opens the System Information tool. In the System Summary section it reports Credential Guard and virtualization-based security status. It is read-only but opens a graphical window, so use it interactively rather than in a script.

> [!important]+ Lab boundary
> Enabling Credential Guard changes boot behaviour and may require a restart. Do it only in a disposable virtual machine with nested virtualization support and a snapshot.

## 5. Advanced Topics

Remote credential guard extends the concept to remote desktop sessions. The Remote Credential Guard feature keeps credentials on the client machine while the remote session uses them for single sign-on. This reduces exposure on a shared or compromised server.

Windows Hello for Business uses an asymmetric key pair stored in the Trusted Platform Module or a security device. The private key never leaves the device. Credential Guard complements this by protecting derived tickets after authentication.

Researchers study attacks against virtualization-based security. A vulnerability in the hypervisor or in the secure kernel could break isolation. Such bugs are rare and highly valuable. Defenders apply firmware and operating system updates promptly to reduce this risk.

Compatibility issues often involve drivers that perform direct hardware access from kernel mode. Hypervisor-Protected Code Integrity blocks unsigned or incompatible drivers. Deployment should begin with a pilot group and use compatibility reporting.

For detection, monitor whether Credential Guard is running across the fleet. A host where the service stops unexpectedly may have been attacked or misconfigured. [[Windows-Security-Config-Audit-PS]] can collect this setting at scale.

## 6. Deployment Worked Example

An organisation wants to reduce pass-the-hash risk on administrative workstations. It first checks hardware support with msinfo32 and confirms that 64-bit virtualization extensions and Secure Boot are available. It verifies that BitLocker recovery keys are stored in a protected directory because enabling virtualization-based security can change measured boot state.

It then pilots the feature on five machines. After a reboot it runs Get-CimInstance against the Win32_DeviceGuard class and confirms that Credential Guard appears in the running services list. It checks for the LsaIso process. Both checks must pass before the pilot is considered successful.

The team tests a credential dumping tool from an authorized lab machine against the pilot host. Without Credential Guard the tool would obtain NTLM verifiers and Kerberos tickets from LSASS memory. With Credential Guard the dump lacks those long-lived secrets. This test confirms that protection is real rather than merely configured.

The team then checks application compatibility. A legacy driver reports an error under virtualization-based security. Rather than disable Credential Guard globally, the team updates the driver. If no update exists, the host is excluded from the pilot and tracked for replacement.

Deployment continues in phases. Each phase verifies runtime status rather than relying on registry configuration. A machine where Credential Guard is configured but not running is treated as unprotected.

## 7. Failure Analysis

The most common cause of a failed deployment is incompatible hardware or firmware. UEFI must support virtualization extensions and Secure Boot. Legacy BIOS systems cannot enable the feature.

The second cause is a driver that cannot run under virtualization-based security. Compatibility tools identify the driver before deployment. Removing or updating the driver is safer than disabling the protection.

The third cause is configuration that exists but is not active. A registry value may be set while the hypervisor failed to start. Runtime verification with Get-CimInstance and the LsaIso process check catches this.

> [!warning+] Recovery keys first
> Changing virtualization-based security settings can trigger BitLocker recovery. Confirm recovery key availability before any change.

## Summary

Credential Guard uses virtualization-based security to isolate derived credentials in LsaIso.exe, blocking classic LSASS dumping and pass-the-hash attacks. It requires compatible hardware and firmware, and its runtime status must be verified. It does not protect passwords at entry or access tokens in use.

## Cross-Links

- [[LSASS]] is the process whose secrets are moved.
- [[Trusted-Boot-Windows]] and [[Secure-Boot-Windows-OS]] are boot prerequisites.
- [[Driver-Signing]] covers Hypervisor-Protected Code Integrity.
- [[NTLM]] and [[Kerberos-Windows]] supply the protected secrets.

## References

- [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — Microsoft. 2026. Accessed 2026-11-25.
- [How Credential Guard works](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard-how-it-works) — Microsoft. 2026. Accessed 2026-11-25.
- [Virtualization-based security](https://learn.microsoft.com/en-us/windows/security/hardware-security/virtualization-based-security) — Microsoft. 2026. Accessed 2026-11-25.
- [Win32_DeviceGuard class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-deviceguard) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
