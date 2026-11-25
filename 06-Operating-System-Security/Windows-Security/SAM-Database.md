---
title: SAM Database
aliases:
  - Security Accounts Manager
  - Windows SAM Hive
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SAM Database

> [!info]+ Key idea
> The Security Accounts Manager database is the registry hive that stores local account names, group membership and password verifiers, and it is the authority LSASS uses for local logons.

## 1. Fundamentals

The Security Accounts Manager, usually shortened to SAM, is a database stored in the Windows registry. It holds local accounts and groups. Each account record includes a name, a security identifier, group memberships, account flags and a password verifier. Local groups such as Administrators and Users are also defined there.

On a domain-joined machine, domain accounts live in Active Directory on domain controllers. The local SAM still exists and holds local accounts, including the built-in Administrator account. This distinction matters because disabling or deleting a local account does not affect domain accounts, and because attacks against a domain controller target a different database file named ntds.dit.

The SAM file lives under the Windows system configuration directory. It is a registry hive, which means it has the same internal structure as other registry hives: keys, values and binary cells. LSASS opens it through the Configuration Manager and uses it during local authentication.

Windows does not store a reversible password in the SAM. It stores verifiers derived from the password. Modern systems store an NT hash, which is an MD4 digest of the UTF-16 password, and no longer store the older LM hash by default. Attackers who obtain the verifier can use it in a pass-the-hash attack or attempt offline cracking.

> [!note]+ Verifier, not password
> A verifier is a value computed from a password that allows the system to check a guess without storing the original. Windows uses the NT hash as the main verifier for local accounts.

## 2. Technical Internals

The SAM hive contains keys for domains, users and groups. The built-in machine domain is the local computer. Under the users key, each account has a relative identifier and values such as the account name, comment, flags and the hash value. Group keys list member security identifiers.

Password verifier protection has changed over time. Early Windows stored both LM and NT hashes. LM hashes are weak because the password is uppercased, limited to fourteen characters and split into two seven-character pieces. Windows Vista and later disable LM storage by default. The NT hash remains because NTLM requires it.

The SYSKEY mechanism was introduced to protect stored hashes. It derives an encryption key from a system key and encrypts password hashes in the SAM. On modern systems the system key is protected by the Trusted Platform Module or stored in the registry with strong protection. When the system boots, LSASS obtains the key and can decrypt hashes for use.

This design means that an attacker who obtains only the SAM file may not be able to use the hashes without also obtaining the system key and boot key. Historically, tools extracted both from the same system hive. Credential Guard and LSA protection add further barriers by keeping derived secrets out of normal LSASS memory.

When a local logon occurs, Winlogon sends the credentials to LSASS. LSASS looks up the account in the SAM, retrieves the verifier, computes the response from the supplied password and compares. The NTLM protocol section in [[NTLM]] explains the challenge-response exchange in detail.

```mermaid
flowchart TD
    A["Local logon request reaches LSASS"] --> B["LSASS opens SAM hive"]
    B --> C["Account record located"]
    C --> D["Stored verifier decrypted with system key"]
    D --> E["Challenge response computed"]
    E --> F{"Response matches"}
    F --> G["Authentication fails"]
    F --> H["Group membership read from SAM"]
    H --> I["LSASS builds token"]
    I --> J["Logon session created"]
```

The diagram shows that the SAM is consulted both for verification and for token construction. Group membership in the SAM directly determines the groups in a local user's token.

## 3. Security Analysis

The SAM is a high-value target because it concentrates local account verifiers. An attacker with administrative privilege can read the hive and extract hashes. Those hashes can be reused against other machines if the same local password is repeated, which is common in poorly managed environments.

The main defensive control is to reduce the value of local accounts. Use domain or Entra-joined identities, disable the built-in Administrator account where possible, and enforce unique local passwords through a privileged access solution. Rotate local administrator passwords regularly with a tool such as Windows LAPS, which stores a unique password per machine in the directory.

A second control is to protect the hive at rest. BitLocker encrypts the volume that holds the SAM, which blocks offline extraction from a stolen disk. TPM protection of the system key ties decryption to the measured boot state. See [[BitLocker-OS]] and [[Trusted-Boot-Windows]].

A third control is memory protection. LSA protection and Credential Guard restrict access to the running process that uses the SAM. Without these, an attacker with a handle to LSASS can obtain the same material without reading the file.

A common misconception is that a strong password policy alone protects the SAM. It helps against online guessing and offline cracking, but it does not stop pass-the-hash reuse because the verifier itself is the credential. Defences must address verifier theft as well as password strength.

> [!warning]+ Local accounts are a lateral movement path
> A local administrator hash is valid on every machine where that account and password exist. Unique, managed local passwords limit the damage of a single compromise.

## 4. Practical Implementation

These commands inspect local accounts safely. They never export hashes or verifiers.

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordLastSet
```

Get-LocalUser lists local accounts. Select-Object prints name, enabled state, last logon and the date of the last password change. This is a safe inventory. Disabled and stale accounts are candidates for removal.

```powershell
Get-LocalGroup -Name 'Administrators' | Get-LocalGroupMember | Select-Object Name, PrincipalSource
```

Get-LocalGroup selects the Administrators group. The pipeline passes it to Get-LocalGroupMember, which lists members. Select-Object prints each member name and source. PrincipalSource distinguishes local from domain principals. This command only reads.

```powershell
whoami /user
```

The whoami utility prints the current user security identifier. A local account identifier begins with the machine SID, while a domain account begins with the domain SID. This helps identify which database authenticated the session.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LMCompatibilityLevel'
```

Get-ItemProperty reads the LSA compatibility level. The value controls whether LM responses are accepted or sent. A missing value means the system default applies. This is read-only and should be changed only through documented policy.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object CSName, Caption, Version
```

Get-CimInstance queries operating system facts. Select-Object prints computer name, edition and version. The computer name appears in local security identifiers.

```powershell
Get-Command Get-LocalUser -Syntax
```

Get-Command prints the syntax of Get-LocalUser. Confirm parameter names before writing inventory scripts.

> [!important]+ No extraction
> Do not copy the SAM or SYSTEM hive files into documents, and do not run hash extraction utilities. The commands above are safe administrative inventory steps.

## 5. Advanced Topics

Domain authentication uses a different database. Active Directory stores account data in ntds.dit and distributes it through replication. An attacker who compromises a domain controller can extract that file and obtain verifiers for every domain account. Protecting domain controllers requires dedicated controls beyond the local SAM. This topic is covered in `11-Identity-and-Access-Management/` by path text.

Credential Guard changes what LSASS holds. With Credential Guard enabled, NTLM-derived secrets used for single sign-on are stored in an isolated process. Classic credential dumping of LSASS yields far less useful material. Attacks then shift to capturing credentials at login or abusing tokens. See [[Credential-Guard]].

Researchers study SYSKEY and boot key derivation. The boot key is assembled from several registry values in a machine-specific order. Understanding the derivation matters for forensic acquisition and for explaining why a hive alone is not enough. It is not necessary for day-to-day administration.

Password auditing for local accounts can be done safely by checking policy rather than by cracking. Verify that password length and complexity meet the organizational baseline, that lockout policy is configured, and that local administrator passwords are managed. [[Security-Baselines-Windows]] describes the baseline sources.

## Summary

The SAM database stores local accounts, groups and password verifiers in a registry hive. LSASS uses it for local logons and token construction. Verifier theft enables pass-the-hash attacks, so local account hygiene, BitLocker, LSA protection and Credential Guard are the main defences.

## Cross-Links

- [[LSASS]] is the process that uses the SAM.
- [[NTLM]] describes the verification protocol.
- [[BitLocker-OS]] protects the volume that holds the hive.
- Identity services: `11-Identity-and-Access-Management/` as path text.

## References

- [Security Accounts Manager](https://learn.microsoft.com/en-us/windows/win32/secauthn/security-account-manager) — Microsoft. 2026. Accessed 2026-11-25.
- [Local Users and Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/working-with-local-users-and-groups) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Configuring additional LSA protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
