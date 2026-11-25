---
title: Windows Authentication Architecture
aliases:
  - Windows Logon Architecture
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Authentication Architecture

> [!info]+ Key idea
> Windows authentication separates the secure logon interface, the Local Security Authority, protocol packages and account databases so that credentials are verified by one trusted process and an access token is issued only after success.

## 1. Fundamentals

Authentication is the process of proving an identity. Windows must authenticate users in several situations. A user logs on at the keyboard. A user connects to a shared folder over the network. A service starts under an account. A remote desktop session opens. Each situation uses the same core components but different protocol packages.

The main components are winlogon.exe, LogonUI, the Local Security Authority subsystem, security packages and account databases. Winlogon manages the interactive logon session and the secure desktop. LogonUI collects credentials from the user. The Local Security Authority subsystem, called LSASS, coordinates authentication and builds access tokens. Security packages implement protocols such as Kerberos and NTLM. Account databases hold account information and password verifiers.

A local account is stored in the Security Accounts Manager database on the local machine. A domain account is stored in Active Directory on domain controllers. A Microsoft account is authenticated through an online service and cached locally in a limited form. The choice of account type determines which database answers the request and which protocol is used.

After authentication succeeds, LSASS creates an access token that contains the user's security identifier, group identifiers and privileges. Every process started by that user carries the token. Access checks described in [[Security-Reference-Monitor]] use it.

> [!note]+ Authentication versus authorization
> Authentication answers who the user is. Authorization answers what that user may do. LSASS performs authentication and issues the token. The Security Reference Monitor performs authorization on every object access.

## 2. Technical Internals

The interactive logon flow begins when a user presses the secure attention sequence, normally Control-Alt-Delete. Winlogon receives this sequence and switches to a secure desktop. Only trusted processes can run on that desktop. LogonUI displays credential providers, which are plug-ins that collect a password, smart card, PIN or biometric sample.

The credentials pass to LSASS through a local procedure call. LSASS selects a security package based on the account type and the logon scenario. For a domain account in a domain environment, the Kerberos package contacts a domain controller. For a local account, the package uses the local Security Accounts Manager. NTLM may be used when Kerberos is unavailable, such as with a local account or an IP address.

The package verifies the credential. For Kerberos, the domain controller issues a ticket-granting ticket and LSASS obtains a service ticket for the machine. For NTLM, the local database or domain controller checks a password-derived verifier through a challenge-response exchange. Details are in [[Kerberos-Windows]] and [[NTLM]].

On success LSASS builds the token. It queries group membership from the account database, adds well-known groups such as Everyone and Users, adds privileges assigned through policy, and attaches an integrity level. For an administrator, User Account Control may produce two tokens: a full token and a filtered token. The filtered token becomes the default for the session. See [[UAC-Windows]].

Winlogon then creates the first process of the session, normally explorer.exe, using the filtered token. It loads the user profile, maps network drives and applies Group Policy settings.

```mermaid
flowchart TD
    A["User presses secure attention sequence"] --> B["Winlogon switches to secure desktop"]
    B --> C["LogonUI collects credentials"]
    C --> D["Credentials sent to LSASS"]
    D --> E{"Domain account"}
    E --> F["Kerberos package contacts domain controller"]
    E --> G["NTLM package uses local verifier"]
    F --> H["Account database validates credential"]
    G --> H
    H --> I["LSASS builds access token"]
    I --> J["UAC may create a filtered token"]
    J --> K["Winlogon starts user session"]
    K --> L["Access checks use the new token"]
```

This diagram is the reference flow for the rest of the authentication notes. The important trust boundary is the secure desktop: credential collection happens in a process that ordinary applications cannot control. The second important boundary is LSASS, which is the only component that should see plaintext credentials during logon.

Network authentication differs. When a user accesses a file share, the client requests a service ticket or an NTLM challenge from the server. The server validates the ticket or forwards the challenge to a domain controller. No new interactive token is created on the server for the user's desktop, but the server creates an impersonation token for the request. This distinction explains why remote logon types have different event identifiers.

Service logons use stored credentials. A service configured to run under a domain account has its password stored as a credential in the LSA secrets area, protected by the operating system. Managed service accounts and group managed service accounts remove the need to manage a static password by retrieving one automatically. These are covered in `11-Identity-and-Access-Management/` by path text.

## 3. Security Analysis

The architecture concentrates sensitive material in LSASS. During logon LSASS may hold plaintext passwords briefly, Kerberos tickets, and NTLM verifiers. That is why credential dumping tools target its memory. Defences include LSA protection as a Protected Process Light, Credential Guard, and restricting debug privileges. See [[LSASS]] and [[Credential-Guard]].

A second risk is weak protocol fallback. Kerberos is stronger than NTLM because it provides mutual authentication and does not send password-derived responses to the server. If an environment allows NTLM fallback, an attacker can force downgrade and capture responses for offline cracking or relay. Disabling NTLM where possible and enabling Extended Protection for Authentication reduces this risk.

A third risk is the secure attention sequence. If a malicious process could display a fake logon screen, it could collect credentials. Windows prevents this by tying credential entry to the secure desktop and by requiring Winlogon to switch desktops. Applications that draw their own credential prompts do not have this protection, which is why phishing-resistant authentication such as smart cards and passkeys matters.

A fourth risk is token manipulation. Tokens carry group membership and privilege decisions made at logon. If an attacker steals a token or adds a group through a flaw, the reference monitor will honour it. Token theft and SID history abuse are common post-compromise techniques. See [[Windows-Access-Tokens-Sec]] and [[Windows-SIDs-Sec]].

> [!warning]+ Single high-value process
> LSASS is a single point of failure for credentials. Protect it with LSA protection and Credential Guard, and monitor attempts to open it with suspicious access rights.

## 4. Practical Implementation

These read-only commands observe authentication state. They do not reveal or export credentials.

```powershell
whoami /user
```

The whoami utility prints the current user security identifier. The user parameter limits output to identity information. This shows the identity LSASS placed in the current token.

```powershell
whoami /groups
```

The groups parameter lists groups and the mandatory integrity level in the current token. This is the set of identifiers the Security Reference Monitor will consider during access checks.

```powershell
whoami /priv
```

The priv parameter lists privileges and whether each is enabled. Privileges are assigned at token creation from policy. This output helps explain why some administrative actions fail.

```powershell
Get-Process -Name lsass -ErrorAction SilentlyContinue | Select-Object Id, ProcessName, Path
```

Get-Process selects the LSASS process by name. The ErrorAction parameter with SilentlyContinue avoids an error if the process name is hidden by protection. Select-Object prints identifier, name and path. This confirms that LSASS is running as a user-mode process.

```powershell
query user
```

The query user command lists active user sessions and their identifiers. It is read-only. Session identifiers connect interactive logons to processes and events.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4624 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the Security log. FilterHashtable accepts a hash table with LogName and Id keys; identifier 4624 is a successful logon. MaxEvents limits the result to five records. The pipeline prints time, identifier and provider. Auditing must be enabled for records to appear. See [[Windows-Security-Auditing]].

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Domain, PartOfDomain, DomainRole
```

Get-CimInstance queries Win32_ComputerSystem. Select-Object prints domain membership facts. These determine whether Kerberos to a domain controller or local account validation is used.

> [!important]+ No credential access
> None of these commands extract secrets. Reading logon events and token information is safe. Do not attempt to dump LSASS memory outside an authorized lab.

## 5. Advanced Topics

Windows Hello changes the interactive flow. A PIN or biometric gesture unlocks a key stored in the Trusted Platform Module or in a secure device. The key releases a credential that LSASS uses. The biometric data stays on the device. This reduces phishing risk because the credential is bound to the origin. See [[TPM-Integration-Windows]].

FIDO2 security keys extend the same model to passwordless logon. Windows supports security keys as a credential provider. The authentication ceremony relies on public-key cryptography, which means no reusable password is sent to the relying party. This is a major improvement over NTLM challenge-response.

Windows also supports local security authority authentication packages that organizations can add. A custom package can implement smart card or third-party identity integration. Because packages load into LSASS, a flawed package can compromise the most sensitive process on the system. Microsoft requires packages to be signed and carefully tested.

Researchers examine token creation through kernel debugging and event correlation. The SeCreateTokenPrivilege and related internal routines are of interest because a bug there could create an arbitrary token. Such bugs are rare but severe. Most real attacks instead steal an existing token or abuse delegated credentials.

For defenders, authentication monitoring combines several event identifiers. Successful logon 4624, failed logon 4625, special logon 4672 and account lockout 4740 form a core set. Correlating them with process creation and network connections produces a reliable view of interactive and remote access. [[Windows-Event-Log-Analysis-PS]] demonstrates queries.

## Summary

Windows authentication uses Winlogon and LogonUI to collect credentials securely, LSASS to verify them through Kerberos or NTLM, and account databases to store verifiers. Success produces an access token that drives all later authorization. Credential concentration in LSASS and protocol fallback are the main risks.

## Cross-Links

- [[Winlogon]], [[LSASS]] and [[SAM-Database]] examine individual components.
- [[Kerberos-Windows]] and [[NTLM]] cover the protocols.
- [[Windows-Authentication-Flow]] presents the full flow with a diagram.
- Identity concepts: `11-Identity-and-Access-Management/` as path text.

## References

- [Windows authentication architecture](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/windows-authentication-architecture) — Microsoft. 2026. Accessed 2026-11-25.
- [Winlogon](https://learn.microsoft.com/en-us/windows/win32/secauthn/winlogon) — Microsoft. 2026. Accessed 2026-11-25.
- [Local Security Authority](https://learn.microsoft.com/en-us/windows/win32/secauthn/local-security-authority) — Microsoft. 2026. Accessed 2026-11-25.
- [Kerberos in Windows](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
