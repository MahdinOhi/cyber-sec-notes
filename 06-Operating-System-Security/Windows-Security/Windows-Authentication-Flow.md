---
title: Windows Authentication Flow
aliases:
  - Windows Logon Flow
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Authentication Flow

> [!info]+ Key idea
> The Windows authentication flow moves a credential from the secure desktop through Winlogon and LSASS to a protocol package and account database, then produces the token used for every later access check.

## 1. Fundamentals

This note walks through authentication as a single end-to-end process. It consolidates the component descriptions in [[Winlogon]], [[LSASS]], [[SAM-Database]], [[Kerberos-Windows]] and [[NTLM]]. The goal is to make the sequence easy to follow and to show where security decisions occur.

The flow begins when a user presses the secure attention sequence and ends when the user's first process starts with an access token. Along the way the system selects a protocol, verifies a credential, reads group membership and constructs a token.

Two cases are worth distinguishing. A domain logon uses Kerberos against a domain controller. A local logon uses NTLM against the local Security Accounts Manager database. The first part of the flow is identical, and the protocol branch is where they diverge.

> [!note]+ Interaction with authorization
> Authentication proves the identity and issues a token. Authorization uses that token on every object access. The two flows meet when the token is attached to a process. See [[Windows-Access-Check-Flow]].

## 2. Technical Internals

The full interactive flow has eleven steps.

1. The user presses Control-Alt-Delete. Winlogon receives the sequence because it is intercepted below ordinary applications.
2. Winlogon switches to the secure desktop. Only trusted processes can display windows there.
3. LogonUI loads credential providers and displays the logon interface. The user enters a password, PIN or smart card credential.
4. LogonUI passes the credential to Winlogon, which sends it to LSASS through a local procedure call.
5. LSASS determines the account authority from the user name and domain. This selects the protocol package.
6. For a domain account, the Kerberos package contacts the Key Distribution Center on a domain controller and obtains a ticket-granting ticket. For a local account, the NTLM package uses the local verifier.
7. The account database or domain controller returns the verification result and group information.
8. LSASS builds an access token containing the user security identifier, group identifiers, privileges, default owner and integrity level.
9. If the account is an administrator and User Account Control is enabled, LSASS creates both a full token and a filtered token.
10. Winlogon receives the token handle and starts the user initialization programs and shell.
11. Every process in the session carries the token, and the Security Reference Monitor uses it for access checks.

```mermaid
flowchart TD
    A["User presses secure attention sequence"] --> B["Winlogon switches to secure desktop"]
    B --> C["LogonUI collects credentials"]
    C --> D["Winlogon sends credentials to LSASS"]
    D --> E["LSASS identifies account authority"]
    E --> F{"Domain account"}
    F --> G["Kerberos contacts domain controller"]
    F --> H["NTLM uses local SAM verifier"]
    G --> I["Verification result and groups returned"]
    H --> I
    I --> J["LSASS builds access token"]
    J --> K{"Administrator account"}
    K --> L["Create full and filtered tokens"]
    K --> M["Create standard token"]
    L --> N["Winlogon starts user session"]
    M --> N
    N --> O["Processes use token for access checks"]
```

The branch at Domain account is the main decision in the flow. The integrity of the secure desktop and of LSASS protects everything before the branch.

Network authentication follows a shorter flow. A client requests a service ticket or sends an NTLM negotiate message to a server. The server validates the proof and creates an impersonation token for the request. No full user session starts on the server unless remote desktop or another interactive logon is used.

Service logons use stored credentials. LSASS reads the service account credential from its protected store and performs a logon of type service at startup. Managed service accounts remove the need for a static password.

## 3. Security Analysis

Each step in the flow has a specific risk. Credential entry can be phished if it happens outside the secure desktop. The credential path to LSASS can be intercepted by a malicious credential provider. LSASS can be dumped for cached secrets. Protocol selection can be downgraded to NTLM. Token creation can be influenced by SID history.

Defences map to these steps. Application control restricts credential providers. LSA protection and Credential Guard protect LSASS. Policy disables LM and NTLMv1. SID filtering blocks forged history. Smart cards and FIDO2 keys reduce the value of phished credentials.

> [!warning]+ The secure desktop is a boundary
> Training users to press Control-Alt-Delete before entering credentials is a simple and effective defence against fake logon screens.

## 4. Practical Implementation

These commands observe the flow. They are read-only and do not expose credentials.

```powershell
whoami /user
```

The whoami utility prints the current user security identifier. It reflects the token created in step eight or ten of the flow.

```powershell
whoami /groups
```

The groups parameter prints group identifiers and integrity level. These values came from the account database and were inserted into the token by LSASS.

```powershell
query user
```

The query user command lists active sessions. Each session corresponds to a Winlogon instance and a token created by this flow.

```powershell
Get-Process -Name winlogon,lsass -ErrorAction SilentlyContinue |
    Select-Object ProcessName, Id, SessionId
```

Get-Process selects both key processes. ErrorAction handles protected processes. Select-Object prints name, identifier and session. This confirms the two processes in the flow are running.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4624 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4624 records successful logons. The logon type in the message shows which path of the flow was used. Auditing must be enabled. Read only.

```powershell
klist
```

The klist utility lists cached Kerberos tickets. Presence of a ticket-granting ticket confirms the domain branch of the flow was used. Read only.

> [!important]+ No credential access
> Do not attempt to read memory from LSASS or to capture credentials. The commands above observe identity and events only.

## 5. Advanced Topics

Windows Hello changes the credential step. A PIN unlocks a key in the TPM or a security device, and the resulting authentication uses asymmetric cryptography. The credential provider still feeds LSASS, but no reusable password travels through the flow. [[TPM-Integration-Windows]] explains key protection.

Remote Credential Guard changes the remote variant. Credentials stay on the client and the remote host receives only delegated proof. This reduces exposure on servers that many administrators connect to.

FIDO2 security keys use public-key cryptography bound to the relying party. A phishing site cannot reuse the assertion. This is the strongest practical answer to credential phishing in the flow.

Researchers study token theft as a post-authentication bypass. Instead of attacking the credential path, an attacker steals the token after step ten. [[Windows-Access-Tokens-Sec]] covers the defences.

## Summary

The authentication flow moves from secure desktop to Winlogon, LSASS, a protocol package and an account database, then produces a token. Domain and local logons diverge at protocol selection. Each step has a specific defence, and token theft bypasses the earlier steps.

## Cross-Links

- [[Windows-Authentication-Architecture]] lists the components.
- [[Winlogon]] and [[LSASS]] examine the two trusted processes.
- [[Windows-Access-Check-Flow]] continues with authorization.
- [[UAC-Windows]] explains the two-token branch.

## References

- [Windows authentication architecture](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/windows-authentication-architecture) — Microsoft. 2026. Accessed 2026-11-25.
- [Interactive logon](https://learn.microsoft.com/en-us/windows/win32/secauthn/interactive-logons) — Microsoft. 2026. Accessed 2026-11-25.
- [Secure logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-require-ctrl-alt-del) — Microsoft. 2026. Accessed 2026-11-25.
- [Kerberos overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
