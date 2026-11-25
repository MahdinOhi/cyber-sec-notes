---
title: Winlogon
aliases:
  - Windows Logon Process
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Winlogon

> [!info]+ Key idea
> Winlogon is the trusted user-mode process that owns the secure desktop, captures the secure attention sequence and coordinates interactive logon, lock and logoff with LSASS.

## 1. Fundamentals

Winlogon is a component of the Windows logon architecture. It runs as a user-mode process named winlogon.exe in every interactive session. Its job is to manage the user session lifecycle: logon, lock, unlock and logoff.

The most important feature is the secure attention sequence, normally Control-Alt-Delete. This key combination is intercepted below ordinary applications. Winlogon receives it and switches the desktop to a secure desktop. On that desktop only trusted processes may run. LogonUI displays credential providers there, so a malicious application cannot draw a convincing fake logon box and capture a password.

Winlogon does not verify credentials itself. It collects them through LogonUI and passes them to the Local Security Authority subsystem. It then receives the resulting token and starts the user's shell. Throughout the session it maintains notification packages and responds to lock and unlock events.

> [!note]+ One per session
> Windows runs a separate winlogon.exe instance for each interactive session. Remote Desktop sessions and console sessions each have their own. This is why process inventories show more than one Winlogon on a server.

## 2. Technical Internals

Winlogon manages several desktops. The default desktop holds normal applications. Winlogon also creates a secure desktop and a screensaver desktop. Switching desktops changes which window station and desktop the input thread belongs to. Applications on the default desktop cannot send messages to windows on the secure desktop, which prevents spoofing.

Credential providers are COM components registered on the system. They implement interfaces that describe the fields they need and return collected credentials. Password, smart card and PIN providers are common. Third parties can install their own providers. Because providers run in the logon user interface process and handle credentials, they must be trusted and signed.

Notification packages are DLLs loaded by winlogon to receive password change events. They allow software to react when a user password changes. A malicious notification package can capture the new password, which is why registration of such DLLs is monitored. GINA was the older replacement mechanism before Vista; modern Windows uses credential providers.

Winlogon communicates with LSASS through local procedure calls. It calls functions such as LogonUser through the authentication packages that LSASS hosts. After successful authentication, LSASS returns token handles. Winlogon starts the user shell with that token, normally explorer.exe. It applies the user profile and Group Policy settings during this phase.

Winlogon also hosts the screen saver and lock screen logic. When the machine locks, Winlogon switches to the secure desktop and displays the lock interface. Unlocking requires authentication again. This means the same credential path is reused for lock and logon.

Several registry values configure Winlogon behaviour. Under the Winlogon key, Shell names the program started after logon, Userinit lists programs run during user initialization, and Notify lists notification packages. Attackers modify these values for persistence because Winlogon starts them before the user's normal applications. Monitoring these keys is a standard detection task.

```mermaid
flowchart TD
    A["Secure attention sequence pressed"] --> B["Winlogon receives input"]
    B --> C["Switch to secure desktop"]
    C --> D["LogonUI loads credential providers"]
    D --> E["User supplies credentials"]
    E --> F["Winlogon sends request to LSASS"]
    F --> G["LSASS validates and builds token"]
    G --> H{"Success"}
    H --> I["Return to logon UI with error"]
    H --> J["Winlogon receives token"]
    J --> K["Userinit and shell start"]
    K --> L["Session running under token"]
```

The diagram shows that Winlogon is a coordinator. It owns the secure surface and the session, while LSASS owns credential verification. The trust boundary between them is a local procedure call channel.

## 3. Security Analysis

Winlogon is a high-value target because it controls the credential entry point. An attacker who can replace the Shell or Userinit value gains persistence with the user's token. This is a common technique after initial access. Defenders monitor changes to those registry values and to the notification package list.

A second risk is fake credential interfaces. Applications that prompt for credentials without the secure desktop do not have Winlogon's protection. Users cannot tell a genuine secure desktop from a well-drawn application window unless they train themselves to press Control-Alt-Delete first. Security awareness training should reinforce this habit.

A third risk is credential provider abuse. A malicious provider can record every credential entered at logon. Installing a provider requires administrative privilege, so this is a post-compromise persistence technique. Application control policies can restrict which DLLs load into the logon interface.

A fourth risk relates to localization and accessibility. The secure attention sequence can be intercepted by remote desktop client behaviour. On some configurations the client sends Control-Alt-Delete to the remote session rather than handling it locally. Analysts must understand this when reproducing logon flows in a lab.

> [!warning]+ Persistence location
> The Winlogon registry keys are trusted startup locations. Any unexpected value in Shell, Userinit or Notify deserves investigation.

## 4. Practical Implementation

These commands inspect Winlogon configuration and processes. They are read-only.

```powershell
Get-Process -Name winlogon -ErrorAction SilentlyContinue | Select-Object Id, SessionId, Path
```

Get-Process selects winlogon processes by name. ErrorAction with SilentlyContinue suppresses errors when a name is unavailable. Select-Object prints identifier, session identifier and path. More than one row is normal on a server with remote sessions.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' |
    Select-Object Shell, Userinit, Notify
```

Get-ItemProperty reads values from the Winlogon registry key. The quoted string is a PowerShell provider path. Select-Object prints the three startup-related values. Unexpected entries are a persistence indicator. Do not edit these values in a production system.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -Name Shell
```

The Name parameter limits Get-ItemProperty to one value. This produces a compact result suitable for a script comparison. It is read-only.

```powershell
query session
```

The query session command lists terminal sessions and their states. It is read-only. Each active session has its own Winlogon process.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4611 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent queries the Security log. FilterHashtable selects identifier 4611, which records a trusted logon process registration. MaxEvents limits output. The Message property contains human-readable detail. Auditing must be enabled for records to exist.

```powershell
Get-Command Get-ItemProperty -Syntax
```

Get-Command prints the syntax of Get-ItemProperty. Confirm the Name and Path parameters before writing audit scripts.

> [!important+] Lab safety
> Changing Winlogon registry values can prevent logon. Only view them here. If you practise modification, take a snapshot and plan a recovery path through the registry editor offline.

## 5. Advanced Topics

Credential Guard changes what Winlogon and LSASS can see. With virtualization-based security enabled, the credentials used for single sign-on are held in an isolated process that normal LSASS cannot read. Winlogon still manages the secure desktop, but the secrets move to a protected region. See [[Credential-Guard]].

Windows Hello for Business replaces password entry with a PIN that unlocks a key in the Trusted Platform Module. Winlogon still coordinates the flow, but the credential provider interacts with a security device. The key is bound to the machine and to the identity provider, which reduces replay value.

Researchers study secure desktop bypasses. Some attacks use accessibility features or remote assistance tools to run code on the secure desktop. Others exploit token impersonation after a legitimate logon. These are not failures of the key sequence itself but of surrounding components. Defenders should disable unnecessary accessibility shortcuts on high-value systems.

For detection, Winlogon registry changes pair well with process creation events. A registry write to Userinit followed by an unusual child process is a strong persistence signal. [[Windows-Security-Config-Audit-PS]] shows how to collect these values across hosts.

## Summary

Winlogon owns the secure desktop and the interactive session lifecycle. It captures the secure attention sequence, hosts credential providers, talks to LSASS and starts the user shell. Its registry keys are trusted startup locations and are common persistence targets.

## Cross-Links

- [[Windows-Authentication-Architecture]] places Winlogon in the full flow.
- [[LSASS]] performs the credential verification Winlogon requests.
- [[Windows-Authentication-Flow]] gives a detailed diagram.
- Persistence detection: [[Windows-Security-Config-Audit-PS]].

## References

- [Winlogon overview](https://learn.microsoft.com/en-us/windows/win32/secauthn/winlogon) — Microsoft. 2026. Accessed 2026-11-25.
- [Credential providers](https://learn.microsoft.com/en-us/windows/win32/secauthn/credential-providers) — Microsoft. 2026. Accessed 2026-11-25.
- [Secure attention sequence](https://learn.microsoft.com/en-us/windows/win32/secauthn/secure-attention-sequence) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows logon registry values](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/winlogon) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
