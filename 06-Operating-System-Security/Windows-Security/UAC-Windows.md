---
title: User Account Control on Windows
aliases:
  - Windows UAC
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User Account Control on Windows

> [!info]+ Key idea
> User Account Control gives an administrator two access tokens and requires explicit consent on a secure desktop before a process receives the full privileged token, reducing the impact of everyday administrator sessions.

## 1. Fundamentals

User Account Control, shortened to UAC, was introduced in Windows Vista. Its purpose is to stop every process started by an administrator from running with full administrative privilege. Before UAC, a user who logged on as Administrator had one token with full rights, so any malware they ran inherited those rights.

UAC solves the problem by splitting the administrator identity into two tokens. The filtered token has the Administrators group marked as deny-only and most privileges removed. The full token retains everything. Normal applications start with the filtered token. When an application needs elevation, Windows asks for consent on the secure desktop and then starts it with the full token.

A standard user does not have a full token. Elevation for a standard user requires the credentials of an account with administrative rights. This is called the credential prompt. It is deliberately different from the consent prompt so that users can recognise the situation.

UAC is not a security boundary in the strict sense. Microsoft documents it as a usability mechanism that helps users avoid accidental privilege use. A determined attacker can bypass some UAC behaviours. It is still valuable because it interrupts common malware paths and gives defenders visible events.

> [!note]+ Consent versus credentials
> An administrator sees a consent prompt and clicks yes. A standard user sees a credential prompt and must type an administrator password. Recognising the difference helps prevent social engineering.

## 2. Technical Internals

At logon, LSASS creates both tokens for an administrative account. Winlogon starts the user shell with the filtered token. The full token remains available to the elevation infrastructure.

When an application calls ShellExecute with the runas verb, or when its manifest requests elevation, the Application Information service coordinates the request. It switches to the secure desktop and displays the consent or credential dialog. If the user approves, the service retrieves the full token and starts the process with it.

The filtered token differs from the full token in specific ways. The Administrators group appears with the deny-only attribute, which means it cannot be used to grant access but still appears in the token. Privileges such as SeLoadDriverPrivilege and SeTakeOwnershipPrivilege are removed or disabled. The integrity level of the filtered token is medium, while an elevated process runs at high integrity. See [[Windows-Integrity-Levels-Sec]].

Auto-elevation is an exception mechanism. Some Windows binaries are marked as auto-elevate and can obtain a full token without a prompt when certain conditions are met. They must be signed by Microsoft, located in a secure directory and have specific manifest settings. Attackers try to abuse auto-elevating binaries by making them load a malicious DLL or execute a command on their behalf.

UAC has configurable levels. The highest level prompts for consent on the secure desktop for all elevation requests and for changes to Windows settings. Lower levels reduce prompting but weaken protection. The default setting prompts on the secure desktop for programs but does not dim the desktop for Windows setting changes.

Remote sessions behave differently. UAC prompts appear on the remote desktop, and administrative shares are affected by the LocalAccountTokenFilterPolicy setting. Understanding this matters when administering servers remotely.

```mermaid
flowchart TD
    A["Administrator logs on"] --> B["LSASS creates full and filtered tokens"]
    B --> C["Shell starts with filtered token"]
    C --> D["Application requests elevation"]
    D --> E["Application Information service switches desktop"]
    E --> F{"Administrator or standard user"}
    F --> G["Consent prompt on secure desktop"]
    F --> H["Credential prompt for administrator account"]
    G --> I{"Approved"}
    H --> I
    I --> J["Denied process stays filtered"]
    I --> K["Process started with full token"]
    K --> L["High integrity operations allowed"]
```

The diagram shows the two-token design. The secure desktop is the trust boundary that prevents a malicious application from clicking the prompt or reading the credential entry.

## 3. Security Analysis

UAC reduces risk by making privilege explicit. Malware that relies on silent administrative access fails when the user runs with a filtered token. It also produces an event that defenders can collect.

The main limitation is that UAC is not a boundary. Research has identified many bypass techniques, including abuse of auto-elevating binaries, DLL side loading and token manipulation. Microsoft has fixed individual cases, but the design accepts that a determined administrator-equivalent user can elevate. Treat UAC as a speed bump, not as a wall.

A second issue is prompt fatigue. Users who click yes without reading will approve malicious elevation. Security awareness training should teach users to read the requested publisher and file path. Application control policies such as AppLocker or Windows Defender Application Control provide a stronger control because they decide before the prompt appears.

A third issue is the secure desktop. It protects credential entry, but a compromise that runs before logon or that controls the accessibility tools may interfere. Keep accessibility features configured deliberately on high-value systems.

> [!warning]+ UAC is not a security boundary
> Microsoft documents UAC as a mechanism to reduce accidental privilege use. Do not treat it as isolation between a standard user and an administrator on the same account.

## 4. Practical Implementation

These commands inspect UAC configuration. They are read-only.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, ConsentPromptBehaviorUser, PromptOnSecureDesktop
```

Get-ItemProperty reads UAC policy values. Select-Object prints the master switch, administrator behaviour, user behaviour and secure desktop setting. A missing value means the default applies. This command is read-only.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLUA
```

The Name parameter selects one value. EnableLUA of 1 means UAC is enabled. Changing it requires a reboot and weakens the system, so do not do so in production.

```powershell
whoami /groups
```

The groups parameter prints token groups and integrity level. A filtered administrative token shows the Administrators group as deny-only and medium integrity. An elevated token shows Administrators as enabled and high integrity.

```powershell
whoami /priv
```

The priv parameter prints privileges. A filtered token has far fewer enabled privileges than an elevated one. Compare results before and after elevation in a lab.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4673 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the Security log. Identifier 4673 records a privileged service call, which often accompanies elevation. MaxEvents limits output. Auditing must be enabled.

```powershell
Get-Command Get-ItemProperty -Syntax
```

Get-Command prints syntax for Get-ItemProperty to confirm parameters before scripting.

> [!important]+ Safe changes
> Do not disable UAC or change the secure desktop setting on a production host. If you test UAC levels, use a disposable virtual machine and restore the snapshot afterwards.

## 5. Advanced Topics

Application manifests declare an execution level. A manifest requesting asInvoker uses the token of the parent. requireAdministrator triggers elevation. highestAvailable uses the most privilege available to the current user. Understanding manifests helps explain why some applications prompt and others do not.

Auto-elevation applies to signed Windows binaries with specific manifest settings. Researchers find abuses where an auto-elevating binary can be tricked into loading a DLL from a user-writable path or into executing a command through a documented feature. Defenders reduce risk by keeping the operating system patched and by controlling DLL search paths with application control.

UAC interacts with User Account Control remote restrictions. The LocalAccountTokenFilterPolicy registry value controls whether remote logons by local administrators receive a full token. A value of 1 removes filtering and increases risk because it makes pass-the-hash attacks more useful. A value of 0 preserves filtering. Verify the setting on servers that are administered with local accounts.

For detection, correlate elevation events with process creation. A high-integrity process that appears without a matching consent event may indicate a bypass. [[Windows-Security-Monitoring]] describes how to combine these signals.

## 6. Elevation Worked Example

A user logs on as a member of the local Administrators group. LSASS creates a full token and a filtered token. Winlogon starts explorer.exe with the filtered token. Every process launched from the desktop inherits that filtered token, including a browser and a text editor. Each process runs at medium integrity and cannot write to high-integrity system locations.

The user downloads an installer and runs it. The installer manifest requests administrator rights. ShellExecute asks the Application Information service to elevate. That service switches to the secure desktop and shows a consent prompt. The user clicks yes. The service starts a new instance of the installer with the full token. The installer now runs at high integrity with the Administrators group enabled and privileges restored.

A malicious program running in the same user session cannot click that prompt because it runs on the default desktop. It also cannot read the credential entry at a credential prompt. This is the practical value of the secure desktop. It does not stop the user from approving a malicious request, which is why training matters.

A standard user in the same scenario sees a credential prompt instead. They must type the name and password of an account with administrative rights. If they do, the elevated process runs under that other account, not under the standard user. Event logs will show a logon for the administrator account, which gives an analyst a useful correlation point.

Some Windows binaries auto-elevate. A signed tool in a secure directory with the right manifest can obtain a full token without a prompt. Attackers look for ways to make such tools execute a command or load a DLL from a user-writable location. Microsoft fixes individual cases through updates, but the class of technique remains relevant. Application control reduces the available tools.

UAC also affects remote administration. A local administrator connecting over the network may receive a filtered token unless the LocalAccountTokenFilterPolicy setting is changed. Setting it to 1 removes filtering and makes remote management easier but increases the value of a stolen local administrator hash. The safer approach is to use a dedicated administrative account and accept the filtering.

## 7. Troubleshooting UAC Behaviour

An application that silently fails to write to Program Files is usually running with a filtered token. Check with whoami /groups and whoami /priv inside that application if possible. The correct fix is to run the application elevated through an approved path, not to disable UAC.

An elevation prompt that appears on the wrong desktop in a remote session is usually a remote desktop configuration issue. Verify the session type with query session before changing UAC policy.

An unexpected auto-elevation should be investigated. Record the parent process, the image path and the signature. A signed Windows binary launching a script from a temporary folder is a strong indicator of abuse.

> [!important]+ Verification
> After any UAC policy change in a lab, log off and log back on. Token changes do not apply to existing processes.

## Summary

User Account Control gives administrators a filtered token for normal work and requires consent before full privilege is used. The secure desktop protects the prompt. UAC reduces accidental privilege use but is not a security boundary and can be bypassed by determined attackers.

## Cross-Links

- [[Windows-Access-Tokens-Sec]] describes the two tokens.
- [[Windows-Integrity-Levels-Sec]] explains the medium and high labels.
- [[LSASS]] creates both tokens at logon.
- [[Windows-Authentication-Flow]] shows token assignment in context.

## References

- [User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. 2026. Accessed 2026-11-25.
- [UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration) — Microsoft. 2026. Accessed 2026-11-25.
- [UAC elevation prompts](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works) — Microsoft. 2026. Accessed 2026-11-25.
- [Application manifests](https://learn.microsoft.com/en-us/windows/win32/sbscs/application-manifests) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
