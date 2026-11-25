---
title: LSASS
aliases:
  - Local Security Authority Subsystem
  - lsass.exe
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# LSASS

> [!info]+ Key idea
> LSASS is the Local Security Authority subsystem, the single user-mode process that verifies credentials, builds access tokens and holds the most sensitive authentication material on a Windows host.

## 1. Fundamentals

The Local Security Authority subsystem is a protected user-mode process named lsass.exe. It is the central component of Windows security policy. It verifies users, creates tokens, manages the local security policy, handles password changes and forwards authentication requests to security packages.

LSASS does not store account passwords in plain text on disk. It works with verifiers held in account databases and with tickets issued by Kerberos. During a logon, however, it may hold plaintext credentials briefly, and it holds Kerberos tickets and other secrets for the lifetime of a session. This concentration makes it the primary target of credential theft tools.

LSASS loads security packages, also called security support providers. The most important are Kerberos and NTLM. A package implements protocol-specific verification and returns a result to LSASS. LSASS then constructs the token from account information and policy.

Local security policy includes settings such as password policy, lockout policy and user rights assignment. LSASS reads these from the local database or from domain policy. It enforces them during logon and when granting privileges.

> [!note]+ Not the same as the SAM file
> The Security Accounts Manager database stores account information at rest. LSASS is the running process that uses that information. Both are sensitive, but they require different attack and defence techniques.

## 2. Technical Internals

LSASS is structured around the Local Security Authority, LSA, and the Security Support Provider Interface, SSPI. Applications call SSPI functions to authenticate without knowing protocol details. LSASS dispatches the request to the appropriate package.

During an interactive logon, Winlogon sends credentials to LSASS. LSASS determines the account authority. For a domain account it asks the Kerberos package to obtain a ticket-granting ticket from a domain controller. For a local account it asks the NTLM package to verify against the local verifier. If successful, LSASS queries group membership and privileges, then builds a token with an integrity level.

The token construction step uses internal routines that assemble user and group security identifiers, privileges, owner, default discretionary access control list and integrity SID. LSASS returns handles to Winlogon, which starts the user session. The token then appears in every process of that session.

LSASS holds several categories of secret. Kerberos tickets for active logon sessions are cached to support single sign-on. NTLM verifiers are available for local accounts. LSA secrets include service account passwords and other protected values. With Credential Guard disabled, these live in ordinary LSASS memory and can be read by a process with sufficient rights.

LSA protection runs LSASS as a Protected Process Light. A protected process has a protection level that restricts which other processes may open it with powerful access rights. When LSA protection is enabled, a normal process cannot obtain PROCESS_VM_READ on LSASS, which blocks common credential dumping approaches. A signed driver can still bypass this from kernel mode, which is why driver policy matters too.

Credential Guard goes further by moving certain secrets into an isolated process under virtualization-based security. Ordinary LSASS no longer holds them. See [[Credential-Guard]].

```mermaid
flowchart TD
    A["Winlogon sends logon request"] --> B["LSASS receives credentials"]
    B --> C["SSPI selects security package"]
    C --> D{"Domain account"}
    D --> E["Kerberos package requests ticket"]
    D --> F["NTLM package checks local verifier"]
    E --> G["Account database or domain controller responds"]
    F --> G
    G --> H["LSASS queries groups and privileges"]
    H --> I["LSASS builds access token"]
    I --> J["Token returned to Winlogon"]
    J --> K["Sensitive data cached in LSASS memory"]
```

The final step is the risk. Everything before it is normal operation. The cached material is what attackers seek after gaining a foothold.

## 3. Security Analysis

LSASS is the highest-value single process on a Windows host. A successful dump can yield plaintext passwords, NTLM hashes and Kerberos tickets that enable lateral movement. Tooling such as credential dumpers specifically requests a handle with PROCESS_VM_READ or uses a native API to read memory.

Defence starts with reducing who can open LSASS. Debug privileges such as SeDebugPrivilege allow a process to open almost any process object. Remove unnecessary accounts from the Debug Programs user right. Enable LSA protection so that even privileged user-mode processes are blocked. Enable Credential Guard so that the most valuable secrets are not present in normal LSASS memory.

Kernel-mode attacks remain possible. A malicious or vulnerable driver can read physical memory and ignore protected-process restrictions. Driver signature enforcement, Hypervisor-Protected Code Integrity and the vulnerable driver blocklist address this. See [[Driver-Signing]].

LSASS is also a target for persistence. Authentication packages and notification DLLs loaded into LSASS can capture credentials. Registry keys under the LSA configuration hive control these packages. Monitoring changes to those keys is a standard detection task.

A final issue is availability. If LSASS terminates, Windows shuts down after a short delay because security policy can no longer be enforced. Malware sometimes kills LSASS to disrupt security tools. Endpoint agents should alert on process access to LSASS and on any termination attempt.

> [!warning]+ Credential dumping is an attack technique
> Only practise dumping in an isolated lab with explicit authorization. This note explains the mechanism so defenders can detect and prevent it.

## 4. Practical Implementation

These commands inspect LSASS configuration safely. None read credential material.

```powershell
Get-Process -Name lsass -ErrorAction SilentlyContinue | Select-Object Id, Path, StartTime
```

Get-Process selects lsass by name. ErrorAction with SilentlyContinue handles protected-process access restrictions. Select-Object prints identifier, path and start time. A new start time after a long uptime can indicate a crash or termination.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' | Select-Object RunAsPPL, LsaProtect, DisableRestrictedAdmin
```

Get-ItemProperty reads values from the LSA configuration key. Select-Object prints settings related to LSA protection and restricted administration. Missing values are common; they mean the setting has not been configured. This command is read-only.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'Security Packages'
```

The Name parameter selects one value. Security Packages lists the authentication packages loaded by LSASS. Unexpected entries can indicate a malicious package. Do not modify this value in production.

```powershell
whoami /priv
```

The whoami utility prints privileges in the current token. Look for SeDebugPrivilege. If it is enabled for a standard user account, investigate the user rights assignment.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4656 } -MaxEvents 5 |
    Where-Object { $_.Message -match 'lsass' } | Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the Security log. FilterHashtable selects identifier 4656, which records a request to access an object. MaxEvents limits the result. Where-Object filters messages mentioning lsass. This is a read-only detection query; it requires object access auditing to be enabled.

```powershell
Get-Command Get-Process -Syntax
```

Get-Command prints Get-Process syntax so you can confirm safe parameters before scripting.

> [!important]+ Observation only
> Do not attempt to read LSASS memory. The commands above inspect process metadata and configuration, which is appropriate for authorized administration and study.

## 5. Advanced Topics

LSASS protection interacts with virtualization-based security. When Credential Guard is enabled, LSASS runs in the normal world but delegates secret storage to LsaIso.exe inside the isolated user mode environment. The two processes communicate over a protected channel. Credential dumping of normal LSASS then yields tickets with limited reuse value rather than long-lived secrets.

Researchers study token creation inside LSASS. Bugs in token assembly can produce tokens with unexpected groups. Most attacks avoid this complexity and instead steal a complete token from another process, which requires PROCESS_QUERY_INFORMATION and Token duplication rights.

Kernel debugging reveals the internal structures LSASS uses to track logon sessions. Each logon session has a unique identifier and holds cached credentials. Analysts who understand this structure can explain why a single dump yields many users' secrets on a shared machine.

Detection engineering focuses on process access. Sysmon event identifier 10 records a process opening a handle to another process, including the granted rights and source process. A rule that alerts on any non-approved process requesting broad access to LSASS is effective and low-noise. [[Sysmon-OS]] covers the configuration.

## 6. LSASS Internals Worked Example

A domain user logs on at a workstation. Winlogon sends the credentials to LSASS. LSASS identifies the account as a domain account and loads the Kerberos package through the Security Support Provider Interface. The package contacts a domain controller and obtains a ticket-granting ticket. The ticket and its session key are cached in the logon session so that later service requests do not require the password again.

LSASS then queries the domain for group membership. It builds a token containing the user identifier, group identifiers, privileges from local policy and a medium or high integrity identifier. The token handle is returned to Winlogon, which starts the user session. From this point the token is independent of LSASS. If LSASS were terminated, existing processes would keep their tokens, but Windows would shut down because no new security decisions could be made reliably.

The cached material is the problem. On a system without Credential Guard, the Kerberos tickets and NTLM verifiers used for single sign-on live in LSASS memory. A process with SeDebugPrivilege can open LSASS with broad access and read that memory. This is the mechanism behind common credential dumping tools.

LSA protection changes the handle check. LSASS runs as a Protected Process Light. When another process requests PROCESS_VM_READ, the Process Manager checks the protection level of the target and the source. A normal process is denied even when it holds administrative privilege. A signed driver can still read memory, which is why driver policy is part of the defence.

Credential Guard changes where the secrets live. LsaIso.exe runs in an isolated environment created by virtualization-based security. Normal LSASS sends requests to it and receives results. A dump of normal LSASS no longer yields the long-lived secrets. An attacker then shifts to capturing credentials at the login prompt or stealing tokens from user processes.

Authentication packages are another input. LSASS loads them from a configured registry list. A malicious package can observe every credential that passes through LSASS. Installing a package requires administrative privilege, so this is a persistence technique. Auditors check the Security Packages value for unexpected entries.

## 7. Monitoring LSASS Access

The highest-value detection is a process opening a handle to LSASS with read or duplicate rights. Sysmon event 10 records this with the source image, the target image and the granted access. A rule that alerts on any non-approved source requesting broad access to LSASS is effective and usually quiet.

Event 4656 in the Security log records a handle request, but it requires object access auditing on the LSASS process object and produces more noise. Sysmon is usually the better source.

Process creation events add context. A command-line utility that suddenly appears and opens LSASS is suspicious. Compare the image path and parent process with known administrative tools. Some legitimate backup and monitoring products do access LSASS, so build an allowlist before enforcing alerts.

> [!warning]+ Termination is also suspicious
> LSASS termination causes a system shutdown. Treat it as a high-severity event and look for the process that performed it.

## Summary

LSASS verifies credentials, builds access tokens and caches sensitive authentication material. It is the primary credential-theft target. LSA protection, Credential Guard, careful user rights and driver policy form layered defences. Monitoring handle access to LSASS is a high-value detection.

## Cross-Links

- [[Windows-Authentication-Architecture]] and [[Winlogon]] show how requests reach LSASS.
- [[Kerberos-Windows]] and [[NTLM]] are the packages it hosts.
- [[Credential-Guard]] describes isolation of secrets.
- [[Sysmon-OS]] supplies process-access telemetry.

## References

- [Local Security Authority](https://learn.microsoft.com/en-us/windows/win32/secauthn/local-security-authority) — Microsoft. 2026. Accessed 2026-11-25.
- [Configuring LSA protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) — Microsoft. 2026. Accessed 2026-11-25.
- [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — Microsoft. 2026. Accessed 2026-11-25.
- [Sysmon Event ID 10](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
