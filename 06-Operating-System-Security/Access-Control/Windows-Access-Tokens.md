---
title: Windows Access Tokens
aliases:
  - Windows Access Tokens
  - Access Tokens
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Access Tokens

> [!info]+ Key idea
>
> A Windows access token is a kernel object that describes the security context of a process or thread. It holds the user SID, group SIDs, privileges, integrity level, and other attributes, and the kernel compares it with object security descriptors on every access check.

## Introduction and purpose

When a user logs on to Windows, the Local Security Authority creates a logon session and an access token. Every process started in that session receives a copy of the token. When a thread requests access to a file, registry key, or other object, the kernel reads the token and the object's security descriptor and makes a decision. The token is therefore the Windows equivalent of Linux process credentials. See [[Process-Credentials-Linux]] and [[Security-Descriptors]].

Tokens also explain several everyday behaviours. Adding a user to a group does not change existing tokens, so a new logon is needed. UAC gives an administrator two tokens, one standard and one elevated. Services can run with restricted tokens. See [[UAC]].

> [!note+] Primary and impersonation tokens
>
> A primary token is attached to a process and defines its default identity. An impersonation token lets a thread temporarily act as another identity, which is useful for servers but dangerous if misused. See [[Subjects-and-Objects]].

## Depth level 1: fundamentals

### What a token contains

A token holds the user SID, the SIDs of all groups, a list of privileges with enabled or disabled state, the default owner and discretionary access control list for new objects, the integrity level, the logon session identifier, and flags that describe the token type. See [[Windows-SIDs]] and [[Windows-Privileges]].

### Token creation

The Local Security Authority creates a token after successful authentication. It gathers the user's group memberships from the SAM database or Active Directory and adds well known groups such as Everyone and Authenticated Users. It records the privileges assigned to the user or groups. The token is a snapshot of this data at logon. See [[Identification-and-Authentication]].

### Token lifetime

A token lives until the logon session ends or the process closes it. Group membership changes do not alter an existing token. This is why a user often must sign out and back in after an administrator adds a group. See [[Permissions-and-Policies]].

## Depth level 2: technical internals

### The access check

When a thread opens an object, the object manager obtains the object's security descriptor. The security reference monitor compares the requested rights with the token's user and group SIDs against the DACL entries. It also applies the mandatory integrity check. If all requested rights are granted, the kernel returns a handle with an access mask. See [[DACL-and-ACE]] and [[Windows-Mandatory-Integrity-Control]].

```mermaid
flowchart TD
    A["Thread requests object access"] --> B["Kernel reads primary or impersonation token"]
    B --> C["Kernel reads object security descriptor"]
    C --> D["Integrity level check"]
    D --> E{"Mandatory check passed"}
    E -->|No| F["Deny"]
    E -->|Yes| G["Walk DACL entries using token SIDs"]
    G --> H{"All rights granted"}
    H -->|No| F
    H -->|Yes| I["Return handle with access mask"]
```

The token is the subject side of the decision, and the descriptor is the object side. See [[Reference-Monitor]].

### Token integrity levels

A token carries an integrity level such as low, medium, high, or system. A process inherits the level of its token. Internet facing applications often run at low integrity to limit what they can write. The kernel compares token level with object level before the DACL check. See [[Windows-Integrity-Levels]].

### Restricted tokens

A restricted token contains the normal SIDs plus a list of restricting SIDs. During an access check, both sets must satisfy the DACL. This reduces the effective rights. Browsers and sandboxed applications use restricted tokens to limit what child processes can access. See [[Application-Sandboxing]].

## Depth level 3: security analysis

### Token theft and reuse

Attackers target tokens because a token is the authority to act. If malware steals a token from a privileged process, it can create new processes with that identity. Windows protects high value tokens with protected process settings and Credential Guard. Monitoring for token duplication and unusual process creation is important. See [[Privilege-Escalation-AC]].

### Stale group membership

A token is a snapshot. If an administrator removes a user from a privileged group, an existing token keeps the old group SID until the user logs on again. This can leave access open longer than intended. In high risk cases, terminate the logon session rather than only editing group membership.

### Impersonation risks

A server that impersonates a client must check the client's rights before acting. If it acts with the client's token but accesses a resource using its own authority, a confused deputy bug can occur. The safe pattern is to verify the impersonated token and use it consistently. See [[Subjects-and-Objects]].

### Detection

Audit events that record token manipulation, new logon sessions, and process creation with unusual tokens. Alert on a standard user process gaining a high integrity token. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. These commands inspect tokens and are read-only.

### Inspecting the current token

```powershell
# Show user and group SIDs in the current token
whoami /user
whoami /groups

# Show privileges and their state
whoami /priv

# Show token details through the .NET identity object
[System.Security.Principal.WindowsIdentity]::GetCurrent().AuthenticationType
```

- `whoami /user` prints the user name and SID.
- `whoami /groups` prints group names, SIDs, and attributes.
- `whoami /priv` prints privileges with an enabled or disabled state.
- `[System.Security.Principal.WindowsIdentity]::GetCurrent()` returns an identity object. `.AuthenticationType` describes how the identity was authenticated, such as Kerberos.

Expected output is a set of tables. No elevation is needed. See [[Windows-Privileges]].

### Inspecting token integrity

```powershell
# Show the mandatory integrity level entry from the token
whoami /groups | Select-String -Pattern 'Mandatory Level'

# Show integrity-related SACL entries on a lab object
$acl = Get-Acl -Path C:\Lab
$acl.GetSecurityDescriptorSddlForm("Access")
```

- `whoami /groups` lists groups including the integrity SID. `Select-String` filters it.
- `Get-Acl` reads a descriptor. `GetSecurityDescriptorSddlForm("Access")` prints part of the descriptor in security descriptor definition language. The argument selects which sections to return.

Expected output includes a SID such as `S-1-16-8192` for medium integrity. Reading a descriptor needs read rights on the object. See [[Windows-Integrity-Levels]].

## Depth level 5: advanced topics

### UAC and filtered tokens

When an administrator logs on with UAC enabled, LSA creates two tokens: a filtered standard token used for most processes and a full elevated token used after consent. A process with the standard token cannot perform administrative actions until elevation. See [[UAC]].

### Service accounts and tokens

Services run under an account and receive a token at service start. Configuring a service with a dedicated account and minimal rights limits the effect of compromise. Group Managed Service Accounts provide managed passwords and simplified management. See [[User-Rights-Assignment]].

### Comparison with Linux credentials

| Aspect | Windows token | Linux credentials |
|---|---|---|
| Location | Kernel object handle | Structure attached to task |
| Created at | Logon | Login or exec transition |
| Group data | SIDs | GIDs and supplementary groups |
| Privileges | Named, individually enabled | Capability sets |
| Integrity | Level in token | Security module label |
| Inheritance | Copied to child process | Copied on fork |

### Token manipulation and defences

Tools used in penetration testing can duplicate tokens or create new ones with chosen SIDs. These are powerful capabilities that require privilege. Defences include running with least privilege, enabling Windows Defender and attack surface reduction rules, and monitoring for suspicious process creation. See `06-Windows-Security/` in this vault.

## Worked example: why a group change needs a new login

An administrator adds a user to a local group that grants access to a folder. The user tries to open the folder in their existing session and still gets denied. The administrator runs `whoami /groups` in that session and sees the new group SID is absent. After signing out and back in, the SID appears and access works. The explanation is that the token was created at logon and is a snapshot. This is one of the most common Windows permission support cases. See [[Windows-SIDs]].

## Common mistakes and misconceptions

- Expecting a group change to affect an existing token.
- Treating a disabled privilege as usable. It must be enabled first.
- Ignoring the integrity level when a DACL appears to allow access.
- Assuming all processes in a session have identical tokens under UAC.

## Summary

A Windows access token is the kernel object that carries user SIDs, group SIDs, privileges, integrity level, and other attributes. The kernel compares it with object security descriptors on every access. Tokens are created at logon, so group changes need a new session. Protect tokens from theft and use restricted tokens for untrusted workloads.




## Applied practice

The best way to make the ideas in Windows Access Tokens stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A token is a snapshot, so later group changes are not reflected.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-SIDs]] covers a related part of the same decision and is worth reading next.
- [[Security-Descriptors]] covers a related part of the same decision and is worth reading next.
- [[UAC]] covers a related part of the same decision and is worth reading next.
- [[Process-Credentials-Linux]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

The token is the subject side of every Windows access decision.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A group is added but access does not change; explain the snapshot.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A service runs with a restricted token; describe the effect on the DACL check.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A thread impersonates a client; describe the confused deputy risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Access tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: How access checks work](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-objects) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: Access Token Manipulation](https://attack.mitre.org/techniques/T1134/) — MITRE. Accessed 2026-11-25.
- [[Security-Descriptors]] and [[UAC]].
