---
title: UAC Behavior Lab
aliases:
  - User Account Control Lab
  - Integrity Level Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UAC Behavior Lab

> [!info]+ Key idea
>
> User Account Control gives an administrator two tokens: a standard-user token for ordinary work and a full administrator token used only after consent. In this lab you read UAC policy values, inspect integrity levels, and compare a normal process with an elevated one in a disposable VM.

## Title and Objective

This lab is titled "Observing User Account Control behaviour". Its objective is to explain why a process can appear to run as an administrator yet still lack full privilege. You will read the relevant registry policy, use `whoami /groups` to see the mandatory integrity level, and launch a process with `RunAs` so a consent prompt appears for a human to approve.

By the end of this lab you will be able to:

1. Describe split-token behaviour for members of the Administrators group.
2. Read UAC policy values from the registry.
3. Explain mandatory integrity levels and the default values for standard and elevated processes.
4. Explain the purpose of the secure desktop and consent prompt.
5. State why UAC is not a security boundary in the strict sense.

The theory behind this lab is in [[UAC]], [[Windows-Integrity-Levels]], [[Windows-Mandatory-Integrity-Control]], and [[Windows-Access-Tokens-Sec]].

## Difficulty

Intermediate. The commands are read-only except for launching a process that triggers a consent prompt.

## Learning Outcomes

After this lab you can interpret UAC policy values, identify a process's integrity level, explain token elevation types in event logs, and describe how UAC reduces accidental privilege use while remaining bypassable in some conditions.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- An account that is a member of the local Administrators group.
- PowerShell and Command Prompt available inside the VM.
- Completion of [[Event-Log-Analysis-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `whoami /groups` | Show groups and mandatory integrity level | `whoami /groups` |
| Registry provider | Read UAC policy values | `Get-ItemProperty` |
| `Start-Process -Verb RunAs` | Request elevation through UAC | `Get-Help Start-Process` |
| `Get-Process` | Compare elevated and non-elevated processes | `Get-Process` |
| Event Viewer | Read token elevation type in Event ID 4688 | `Get-WinEvent` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Human approval required
>
> Take a snapshot named `uac-clean`. The elevation step displays a consent prompt that only a person can approve. Do not try to automate or bypass the prompt. Do not disable UAC on a host or production system; if you change a value in the VM, restore it afterwards. All output shown is illustrative and was not generated in the writing environment; integrity strings and values will differ by Windows build.

Create `C:\Lab\UAC` for your notes and screenshots.

## Initial Configuration

Read the policy values and current token:

```powershell
# Purpose: prepare the directory and record UAC policy values.
New-Item -ItemType Directory -Force -Path C:\Lab\UAC | Out-Null
Set-Location C:\Lab\UAC
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop, FilterAdministratorToken |
    Format-List

# Purpose: show the current process integrity level.
whoami /groups | Select-String 'Mandatory Level|Mandatory Label'
```

## Safety Requirements

- Perform all work inside the VM.
- Do not set `EnableLUA` to zero; that requires a reboot and disables UAC.
- Do not attempt to bypass the consent prompt.
- If you change `ConsentPromptBehaviorAdmin`, restore the original value at the end.
- Treat all sample values and integrity strings as illustrative.

## Step-by-Step Procedure

1. Record the four UAC registry values in your notes.
2. Run `whoami /groups` in a normal PowerShell session and note the integrity level.
3. Start a second PowerShell with `Start-Process powershell.exe -Verb RunAs` and approve the prompt manually.
4. In the elevated window, run `whoami /groups` again and compare the integrity level.
5. In both windows, run `Get-Process -Id $PID | Select-Object Id, ProcessName, Path`.
6. If process-creation auditing is enabled, find Event ID 4688 for the elevated process and read the token elevation type.
7. Explain why the same user account produces two different token types.
8. Review the secure desktop setting and explain what changes when it is disabled.
9. Restore any policy value you changed.
10. Close the elevated window and confirm the original session is unaffected.

## Commands and Scripts

Read policy and token information:

```powershell
# Purpose: show the main UAC policy values.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop, FilterAdministratorToken |
    Format-List

# Purpose: show integrity level and group membership for the current token.
whoami /groups

# Purpose: show the current process identity and path.
Get-Process -Id $PID | Select-Object Id, ProcessName, Path
```

Request elevation. This step pauses until a person clicks the consent prompt:

```powershell
# Purpose: request an elevated PowerShell through the UAC consent prompt.
Start-Process -FilePath powershell.exe -Verb RunAs

# In the new elevated window, run:
whoami /groups
Get-Process -Id $PID | Select-Object Id, ProcessName, Path
```

Read the token elevation type from audit data if available:

```powershell
# Purpose: find the 4688 event for the elevated process.
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
    StartTime = (Get-Date).AddMinutes(-10)
} -MaxEvents 10 -ErrorAction SilentlyContinue |
    Where-Object Message -Match 'powershell' |
    Select-Object -First 3 TimeCreated, Id, Message
```

## Expected Output

Illustrative policy values:

```text
EnableLUA                : 1
ConsentPromptBehaviorAdmin : 5
PromptOnSecureDesktop    : 1
FilterAdministratorToken : 0
```

`EnableLUA` of `1` means UAC is on. `ConsentPromptBehaviorAdmin` of `5` prompts for consent for non-Windows binaries in a typical configuration. `PromptOnSecureDesktop` of `1` means the prompt appears on a secure desktop. `FilterAdministratorToken` of `0` means the built-in Administrator account does not use the standard-user token by default.

Illustrative normal token excerpt:

```text
Mandatory Label\Medium Mandatory Level            Label            S-1-16-8192
```

Illustrative elevated token excerpt:

```text
Mandatory Label\High Mandatory Level              Label            S-1-16-12288
```

The user account is the same; the integrity level differs. A medium integrity process cannot write to high integrity objects, which limits accidental or malicious changes.

Illustrative event message fragment:

```text
Token Elevation Type: %%1937
```

This value indicates a full token created through elevation. A limited token is typically shown as `%%1936`. Display text depends on the event viewer and Windows build.

## Technical Explanation

When a member of the Administrators group signs in, Winlogon creates two access tokens. The filtered token has administrator privileges disabled and runs at medium integrity. The full token has those privileges available and runs at high integrity. The initial process, usually Explorer, uses the filtered token. When an application requests elevation through a manifest or `RunAs` verb, UAC asks the user to consent, and the system starts the process with the full token.

Integrity levels are part of Mandatory Integrity Control. Every securable object has an integrity label, and every token has an integrity level. The kernel's security reference monitor compares them during access checks. A lower integrity process cannot write to a higher integrity object even if the discretionary access control list would allow it. This protects browser sandboxes and limits what a medium integrity process can change.

The secure desktop dims the normal desktop and shows the consent prompt on a separate desktop. This makes it harder for a background process to simulate the prompt or read keystrokes. UAC is therefore a convenience and accident-prevention mechanism as much as a security control. Microsoft does not describe UAC as a security boundary, because there are documented design paths that can bypass it with user interaction.

```mermaid
flowchart TD
    A["Administrator signs in"] --> B["Filtered token, medium integrity"]
    A --> C["Full token, high integrity held in reserve"]
    B --> D["Ordinary applications run with limited rights"]
    E["Application requests elevation"] --> F{"User consents on secure desktop?"}
    F -->|"yes"| G["New process uses full token"]
    F -->|"no"| H["Process is not elevated"]
```

## Security Analysis

UAC reduces the chance that a casual action changes system state. A browser exploit running at medium integrity cannot silently install a driver or modify protected system files. The prompt also gives a user a chance to notice an unexpected elevation request. This is useful defence in depth but not a barrier against a determined attacker who already has user interaction.

Attackers can attempt bypasses such as auto-elevating binaries, token manipulation, or social engineering of the prompt. Defenders should not rely on UAC alone. Standard user accounts for daily work, application control, patching, and endpoint monitoring provide stronger protection. Event ID 4688 with token elevation type helps detect unexpected elevation.

Configuration matters. Setting `ConsentPromptBehaviorAdmin` to a value that never prompts removes the user's chance to notice. Disabling `PromptOnSecureDesktop` weakens the prompt's resistance to spoofing. Disabling UAC entirely removes the split-token model. Each of these should be treated as a security regression and flagged in a baseline audit.

## Verification

- `EnableLUA` is `1` in the VM.
- The normal PowerShell shows a medium mandatory integrity level.
- The elevated PowerShell shows a high mandatory integrity level.
- Both processes belong to the same user account.
- The elevation step required a human to approve the prompt.
- Any policy value changed in the lab is restored.
- The original session continues to run at medium integrity after the elevated window closes.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No prompt appears | Account is the built-in Administrator with filtering off | Use a different administrator account or note the configuration |
| `Start-Process -Verb RunAs` opens nothing | Prompt is waiting on the secure desktop | Switch to the secure desktop and approve manually |
| `whoami /groups` shows no integrity line | Command output filtered incorrectly | Run `whoami /groups` without a filter and read the label entry |
| Event 4688 absent | Process creation auditing disabled | Enable it in the VM as in [[Event-Log-Analysis-Lab]] |
| Elevated window still shows medium level | Wrong window inspected | Run the command inside the newly created elevated window |
| Registry value will not change | Policy managed or elevation missing | Record the block and skip the change; do not force it |

## Cleanup

1. Close the elevated PowerShell window.
2. Restore any registry value you changed and confirm with `Get-ItemProperty`.
3. Remove `C:\Lab\UAC`.
4. Shut down the VM and restore the `uac-clean` snapshot.

## Review Questions

1. Why does an administrator receive two tokens at sign-in?
2. What integrity level does a filtered token normally have?
3. What is the purpose of the secure desktop?
4. Why is UAC not considered a strict security boundary?
5. How can Event ID 4688 help detect unexpected elevation?
6. Which policy changes would weaken UAC protection?

## References

- [User Account Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft, current. Accessed 2026-11-25.
- [UAC Admin Approval Mode — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works) — Microsoft, current. Accessed 2026-11-25.
- [Mandatory Integrity Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft, current. Accessed 2026-11-25.
- [whoami — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft, current. Accessed 2026-11-25.
- [Event ID 4688 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6 Least Privilege](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
