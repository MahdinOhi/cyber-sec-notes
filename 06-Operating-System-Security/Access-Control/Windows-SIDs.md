---
title: Windows SIDs
aliases:
  - Windows SIDs
  - Security Identifiers
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows SIDs

> [!info]+ Key idea
>
> A security identifier (SID) is the unique numeric identity Windows uses for accounts, groups, and sessions. Access control entries and tokens name SIDs, not account names, so renaming an account does not change its permissions.

## Introduction and purpose

Windows does not make access decisions using account names. It uses security identifiers. When an account is created, Windows assigns a SID that remains with it for life. If you rename the account, the SID stays the same, so its permissions continue to apply. If you delete the account and create a new one with the same name, the new account has a different SID and does not inherit the old rights.

SIDs appear in access control entries, access tokens, security descriptors, audit records, and group policy. Learning to read them is essential for Windows security work. See [[Windows-Access-Tokens]] and [[DACL-and-ACE]].

> [!note+] Names are display labels
>
> Tools show friendly names by looking up the SID. If the account is deleted, the name cannot be resolved and the tool prints the raw SID. An unexplained SID in a log may be an account that no longer exists.

## Depth level 1: fundamentals

### SID structure

A SID is written as a string beginning with `S-`. A typical form is `S-1-5-21-1234567890-1234567890-1234567890-1001`. The parts have meaning: a revision number, an identifier authority, a domain or machine identifier, and a relative identifier (RID) that identifies the account within that domain. See the references for the full format.

### Well known SIDs

Windows defines standard SIDs for common identities. The Everyone SID represents all users, and S-1-1-0 is its value. The local System account has a well known SID beginning S-1-5-18. Administrators, Users, and Authenticated Users each have a fixed SID. These values are the same on every Windows installation, which makes them useful in policy and also attractive to attackers.

### RIDs and accounts

The final part of a domain SID is the relative identifier. Built in accounts have standard RIDs, such as 500 for the local Administrator account and 501 for Guest. Custom accounts receive higher values. A SID ending in 500 on any machine identifies that machine's Administrator account.

## Depth level 2: technical internals

### Where SIDs are stored

Local account SIDs are stored in the Security Account Manager database, often called SAM. Domain accounts are stored in Active Directory. The local security authority resolves SIDs to names and checks group membership when a token is created. See [[Windows-Access-Tokens]].

### SIDs in tokens and descriptors

An access token holds the user SID and the SIDs of all groups. A security descriptor holds an owner SID and a list of access control entries, each with a trustee SID. During an access check, the kernel compares the SIDs in the token with the SIDs in the entries. See [[Security-Descriptors]].

```mermaid
flowchart TD
    A["Account is created"] --> B["Windows assigns a unique SID"]
    B --> C["SID stored in SAM or Active Directory"]
    C --> D["Logon creates token containing user and group SIDs"]
    D --> E["Object DACL entries name trustee SIDs"]
    E --> F["Access check compares token SIDs with entry SIDs"]
```

The diagram shows why SIDs are the common currency of Windows access control. Names are only for display.

### SID history and migration

Active Directory supports a SID history attribute that carries a migrated account's old SID. This allows access to resources that still reference the old value. It is useful during migrations but can preserve unwanted access, so it should be reviewed and cleared when migration finishes.

## Depth level 3: security analysis

### Account rename and deletion

Because permissions follow the SID, renaming an account preserves all rights. Deleting it does not transfer rights to a new account with the same name. Orphaned SIDs in access control entries can remain after deletion, leaving confusing entries that no longer grant anything. Clean them during periodic review.

### Well known SID abuse

An attacker who adds a well known SID such as Everyone to a resource grants access to all users. An access control entry naming a powerful SID is a high value audit finding. Review entries that include broad groups or the Authenticated Users SID on sensitive objects.

### SID forgery and token manipulation

SIDs are data structures, and a process with sufficient privilege can manipulate tokens. Tools that create tokens with arbitrary SIDs exist for testing and for attack. Defences include kernel validation, protected process settings, and monitoring for token manipulation events. See [[Windows-Access-Tokens]] and [[Privilege-Escalation-AC]].

### Detection

Audit account creation and deletion, and review access control entries containing well known SIDs. Monitor events that indicate a new account with a privileged RID. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. These commands only read identity data.

### Viewing SIDs

```powershell
# Show the current user name and SID
whoami /user

# Resolve a well known account name to its SID
$account = [System.Security.Principal.NTAccount]::new("NT AUTHORITY\SYSTEM")
$account.Translate([System.Security.Principal.SecurityIdentifier]).Value

# Show group SIDs in the current token
whoami /groups
```

- `whoami /user` prints the user name and SID.
- `[System.Security.Principal.NTAccount]::new(...)` creates an account name object. `Translate` converts it to a `SecurityIdentifier`, and `.Value` prints the SID string.
- `whoami /groups` lists group names and SIDs in the current token.

Expected output includes SIDs such as `S-1-5-18` for the System account. No elevation is needed. See [[Windows-Access-Tokens]].

### Viewing SIDs in access entries

```powershell
# Show the owner and access entries of a lab object with SIDs
$acl = Get-Acl -Path C:\Lab
$acl.Owner
$acl.Access | Select-Object -First 5 IdentityReference, AccessControlType, FileSystemRights
```

- `Get-Acl -Path C:\Lab` reads the security descriptor.
- `$acl.Owner` prints the owner, often in name form.
- `$acl.Access` lists entries. `Select-Object` prints the identity, type, and rights for the first five.

Expected output is a short list of entries. Reading a DACL requires read rights on the object. Add `.Translate([System.Security.Principal.SecurityIdentifier]).Value` on an `IdentityReference` to display its SID. See [[DACL-and-ACE]].

## Depth level 5: advanced topics

### Machine and domain SIDs

Every Windows installation has a machine SID, and every domain has a domain SID. Account SIDs combine the domain or machine identifier with a relative identifier. Cloned machines that share a machine SID can cause confusion in workgroups, though domain joined machines use the domain SID for accounts.

### Service SIDs

Modern Windows can assign a SID to a service based on its name. This lets a service have its own identity in access control entries without a separate user account. It supports least privilege for services. See [[Windows-Privileges]].

### SID filtering and trusts

Active Directory trusts can filter SIDs to prevent an attacker in a trusted domain from injecting privileged SIDs into a token. SID history filtering is a related measure. These settings matter in multi domain environments. See `06-Windows-Security/` in this vault.

### SIDs in auditing and detection

Windows events record SIDs as well as names. Analysts should read the SID fields because a name can be spoofed in some event contexts. A SID that does not resolve to an account may indicate a deleted account or a forged token. See [[SACL-and-Auditing]].

## Worked example: finding an orphaned SID

An administrator reviews a folder DACL and sees an entry whose name is a long string of digits, such as S-1-5-21-...-1123. This means the SID no longer resolves to an account, probably because the account was deleted. The entry grants no usable right to a current user, but it is confusing and may indicate leftover access. The administrator confirms with a lookup, documents the finding, and removes the entry after confirming no migration is in progress. This is routine DACL hygiene. See [[DACL-and-ACE]].

## Comparison of Linux and Windows identities

| Concept | Linux | Windows |
|---|---|---|
| User identity | Numeric UID | Security identifier |
| Group identity | Numeric GID | Group SID |
| Stable across rename | UID stays | SID stays |
| Well known values | UID 0 is root | S-1-5-18 is System |
| Stored in | passwd and group files | SAM or Active Directory |

## Common mistakes and misconceptions

- Believing renaming an account changes its permissions. It does not.
- Assuming a new account with the same name inherits old rights.
- Ignoring raw SIDs in logs because they are hard to read.
- Forgetting that well known SIDs grant rights to broad groups.

## Summary

Windows uses security identifiers as the stable identity for accounts and groups. SIDs appear in tokens, security descriptors, and audit records, while names are only display labels. Renaming preserves rights; deleting and recreating does not. Review entries with well known or unresolved SIDs.




## Applied practice

The best way to make the ideas in Windows SIDs stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

An unresolved SID in a log may be a deleted account rather than an attack.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.
- [[Security-Descriptors]] covers a related part of the same decision and is worth reading next.
- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[Accounting-and-Auditing]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Stable identifiers mean a rename does not change permissions and a new account does not inherit old ones.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

An account is renamed; describe what happens to its permissions.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A raw SID appears in a DACL; explain what it means.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An entry names Everyone; describe the exposure.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Security identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Well known SIDs](https://learn.microsoft.com/en-us/windows/win32/secauthz/well-known-sids) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: SID history](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/attributes/security-identifiers) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Windows-Access-Tokens]] and [[Security-Descriptors]].
