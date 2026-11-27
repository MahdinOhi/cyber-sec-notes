---
title: Evidence Access Control
aliases:
  - Access Control for Evidence
  - Evidence Access Logs
tags:
  - digital-forensics
  - chain-of-custody
  - access-control
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Access Control

> [!info]+ Key idea
>
> Access control limits who can reach an item or its digital copy, and an access log records every interaction. Together they show that only authorized people handled evidence and that each interaction is visible to a reviewer.

## 1. Fundamentals: what access control means

Access control is the set of rules and mechanisms that decide who may view, use, move, or change an item. In a custody context it applies to physical items in an evidence room and to digital files on a system. Authentication (proving who a user is) and authorization (deciding what that user may do) are the two parts of the mechanism. An access log (a time-ordered record of interactions) supplies the evidence that the rules were followed.

Access control serves three needs. It reduces the chance of accidental damage by limiting handling. It reduces the chance of deliberate alteration by making actions attributable. It supports review, because a reader can see who interacted with an item.

A beginner example: a forensic image is stored in a folder. Only the evidence custodian and two named analysts have read permission. Others cannot open the folder. When an analyst opens the image, the system writes an entry with the account, time, and action. The access log is separate from the image and is protected from edits by the analysts. A reviewer can later list every person who touched the image.

The principle is least privilege (give each person only the access needed for their task). A custodian may need to move containers but not to analyse images. An analyst may need to read a working copy but not to modify the original. Separation of duties (different people hold different powers) reduces the risk that one person can change both the evidence and its records.

### Access control for physical and digital evidence

Physical controls include locked rooms, cabinets, badges, and visitor logs. Digital controls include user accounts, permissions, and audit logging. Both need records. A badge log shows who entered a room; it does not show which container was opened. An access log shows which file was read; it does not show the physical condition of a drive. The two sources complement each other.

## 2. Technical internals: permissions, roles, and logs

The table below maps roles to typical access. Roles are labels, not real people. A real system names individuals and links them to these roles.

| Role | Physical access | Digital access | Record written |
|---|---|---|---|
| Evidence custodian | Room and containers | Move and list files | Issue, return, storage entries |
| Analyst | Item during examination | Read working copy | Access and examination entries |
| Reviewer | Case file only | Read reports and logs | Review entry |
| System administrator | Server infrastructure | Manage accounts | Administrative audit entry |
| Visitor | Escorted only | None | Visitor log entry |

### Permission models

Two common models appear in practice. Discretionary access control (DAC) lets the owner of a resource decide who may access it. It is simple but weak for evidence, because an analyst who owns a file can grant access to others. Role-based access control (RBAC) assigns permissions to roles and assigns people to roles. It is stronger because permissions follow the job rather than the individual. Mandatory access control (MAC) applies system-wide rules that users cannot override. It is strongest but harder to administer.

For evidence, role-based control is a practical choice. Define a role for custodian, analyst, and reviewer. Give read access to the working copy only. Give no write access to the original image. Record every grant and revocation. When a person leaves the case, revoke access and record the time.

### What an access log contains

An access log entry names the item identifier, the account or person, the action, the time with timezone, the source of the request, and the result. Actions include read, copy, export, hash, mount, and permission change. The result may be success or failure. Failed attempts matter because repeated failures may indicate an attempt to reach unauthorized material.

The log must be protected from the people it monitors. Analysts should not be able to edit or delete it. Store it in a separate system or on write-once media. Give the custodian read-only access to review it. Any change to the log should itself generate an audit entry.

### The access workflow

The diagram shows how a request becomes a recorded access. Each decision point matters.

```mermaid
flowchart TD
  A["User requests access"] --> B{"Account known"}
  B -->|No| C["Deny and log failure"]
  B -->|Yes| D{"Role permits action"}
  D -->|No| C
  D -->|Yes| E{"Item status allows access"}
  E -->|No| C
  E -->|Yes| F["Grant limited access"]
  F --> G["Write access log entry"]
  G --> H["Monitor and revoke when done"]
```

The diagram shows three checks. Identity alone is not enough. The role must permit the action, and the item must be in a state that allows it. An item marked `Disposed` should not be accessible. A failure is logged as well as a success. See [[Digital-Evidence-Audit-Trails]] for the wider log set and [[Evidence-Storage]] for storage states.

## 3. Forensic analysis: reading access records

An access log is an observation about recorded interactions. It shows that an account performed an action at a stated time. It does not prove that a human was at the keyboard. Shared accounts weaken attribution. It does not prove that no unlogged access occurred. A person with administrative power may bypass a poorly designed log.

Interpretation should be limited to supported statements. If the log shows a single read of the working copy by an authorized analyst, the reviewer may interpret that the analyst accessed it. If the log also shows no writes to the original image, the reviewer may interpret that the original was not modified through that system. The reviewer may not claim that the original was never copied, because copying may not be logged by every tool.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. It also does not prove that access was authorized. Access logs carry that part of the story.

Alternative explanations should be considered. A failed login may be a typo or an attempt to guess a password. A read at an unusual hour may be a legitimate urgent task or an unauthorized action. A gap in the log may mean the logging service stopped or the log was cleared. The reviewer should compare the access log with badge records, transfer records, and system logs before choosing an explanation.

### Worked scenario: an unlogged export

An analyst exports a set of files from a working copy for a report. The export tool writes to a folder outside the monitored evidence directory. The access log records the read of the working copy but not the export, because the tool did not report the write to the logging system.

A reviewer sees a read entry and a report that cites files not present in the case folder. The reviewer asks where the files came from. The analyst explains the export and shows the folder. The reviewer writes a note that an export occurred, that it was not recorded in the access log at the time, and that the folder was inspected on a stated date.

The reviewer then checks the hashes of the exported files against the derived evidence records. If they match the recorded derivation, the report's citations can be trusted to that extent. If no derivation record exists, the review states that the export cannot be linked to a verified source.

The lesson is that access control must cover derived output as well as originals. A label and a hash on the working copy do not follow a file that is copied elsewhere. The export should have received its own identifier and been logged. See [[Evidence-Examination-Records]].

## 4. Practical implementation: inspecting permissions on Windows

The `icacls` command shows and changes permissions on Windows files and folders. The example below inspects a fictional evidence folder.

Purpose: display the access control list of a directory so that the reviewer can see who may read it.

Installation: `icacls` is built into Windows. No installation is needed. Run the command in Command Prompt or PowerShell.

Syntax and example:

```powershell
icacls "C:\Lab\Evidence\EX2026-EV-0001"
```

Expected output lists the folder path followed by one line per trustee, such as a role group, with a permission level in parentheses. Interpretation: a reviewer checks that only expected roles appear and that no broad group such as everyone has write access. Common errors include quoting paths with spaces incorrectly and inspecting a shortcut rather than the target. Limitations: `icacls` shows configured permissions. It does not show who actually opened a file; that requires an audit log.

To make access visible, enable auditing for the folder and read the Security log. The example below is illustrative and should be tested in a lab before use.

```powershell
icacls "C:\Lab\Evidence\EX2026-EV-0001" /grant "LabAnalysts:(RX,AD)"
```

The flag `/grant` adds permissions to a trustee. `(RX,AD)` means read and execute plus delete access. For evidence, delete access should normally be withheld. Use read-only permissions for analysts and keep changes with the custodian. Validation status: NOT_TESTED.

Evidence integrity implication: permission inspection is read-only and safe. Changing permissions is a configuration action that must be recorded in the access log. Never use these commands to hide prior access.

## 5. Advanced practice: access control at scale

Large systems centralize identity in a directory service. Accounts are disabled when people leave a case. Permissions are granted for a time window and expire automatically. Every grant, use, and revocation writes an audit event. Automation reduces human error but creates a dependency on the directory service.

Cloud evidence adds another layer. Access to a cloud export may be controlled by the provider as well as the lab. The record should name both. A link or token is not an evidence item; the export it produces is. Hash the export and record the provider's own access log if available.

Encrypted evidence changes the meaning of access. A person may have permission to read an encrypted file without having the key. The access log shows the read, not the content. The report must state whether the contents were examined.

Research topics include attribute-based access control and tamper-evident audit logs. These approaches can improve control but do not remove the need for a named custodian. The core rule remains: only authorized people reach the item, and every interaction is recorded.

## Further depth: designing a control that survives review

A control that works on paper but cannot be reviewed is not useful. Design the access system with the reviewer in mind. Give each item a stable identifier. Make the log searchable by that identifier. Keep consecutive entries in time order. Record failures as well as successes. Protect the log from the accounts it monitors.

Test the control with a simple exercise. Assign an analyst role, attempt to write to the original image, and confirm that the system denies the action and logs the failure. Then attempt to read the working copy and confirm that the read succeeds and is logged. Record the test result. A control that has never been tested may fail silently.

Review the control after any change. Adding a new role, moving the evidence store, or changing the logging service can create gaps. A change that is not recorded becomes an unexplained break in the audit trail. Write a short note for each change with the date, the reason, and the person who approved it.

Finally, keep the human rule in view. Access control cannot tell whether a person followed ethical boundaries. An authorized analyst can still mishandle evidence. The log makes the action visible, which is why it matters. See [[Chain-of-Custody-Failures]] for what happens when controls fail.

## Authorization models in detail

Discretionary access control lets a resource owner grant access. It is convenient but weak for evidence, because a user with write permission can grant it to another account. Role-based access control assigns permissions to defined roles. A person receives a role and inherits its permissions. When the person leaves the case, the role assignment is removed. Mandatory access control applies rules that users cannot override. It is strong but requires more administration.

For a laboratory, role-based control is a practical balance. Define a custodian role that can move items and manage storage records. Define an analyst role that can read working copies but not write to original images. Define a reviewer role that can read reports and logs. Give no role permission to edit audit logs. The system administrator manages accounts but should not read evidence content unless assigned a separate role.

Permissions should expire. A time-limited grant reduces the chance that an account retains access after a case ends. Record the start and end of each grant. When an extension is needed, write a new grant with a new end time. Do not silently extend an old one.

Audit logging must cover failures. A failed attempt to open an original image is as important as a successful read of a working copy. Repeated failures may indicate a misconfigured account or an attempt to reach unauthorized material. The log should record the account, the item, the action, the result, and the time.

## Worked case: a shared account

An investigation uses a shared analyst account. Two analysts know the password. The access log shows a read of a working copy at 09:30 but does not say which person performed it. A reviewer asks who accessed the item.

The answer cannot be determined from the access log. The account identifies a role, not a person. The team checks the room badge log and the analyst's session notes. One analyst was present at 09:30 and has a note describing the read. The reviewer writes that the access is attributed to that analyst by supporting records, not by the access log alone.

The corrective action is to issue individual accounts. Each account is assigned the analyst role and logs separately. The shared account is disabled and the change is recorded. Future access entries then identify a person directly.

The case teaches that authentication strength matters. A password known by several people cannot support attribution. A hash of the image would not help either. A hash supports integrity of bits; it says nothing about who held or read an item. Only the access record and its supporting sources answer that question.

## Review checklist for access control

Ask these questions when you assess whether evidence access was controlled.

1. Are roles defined in writing? A role without a definition cannot be enforced. List what each role may read, copy, or change.
2. Are accounts individual? A shared account cannot support attribution. If one was used in the past, say so in the report.
3. Is least privilege applied? An analyst should read a working copy, not write to the original image. An administrator should manage systems without automatically reading evidence.
4. Are permissions time-limited? Grants that never expire leave old access in place. Record the start and end of each grant.
5. Are failures logged? A denied access attempt is part of the audit trail. Repeated failures deserve review.
6. Is the log protected? People who are monitored by a log must not be able to edit it. Store it separately and restrict changes.
7. Are derived output folders covered? An export outside the monitored directory may be unlogged. Include export locations in the control.
8. Is physical access logged? A badge record shows room entry but not which container was opened. Compare it with the storage and seal records.
9. Were changes recorded? Adding a role or moving the store can create gaps. Write a note for each change.
10. Was the control tested? Attempt a denied action and confirm that it fails and is logged. Record the test result.

## Working with cloud and remote access

Cloud repositories add a second control layer. The provider controls the platform; the laboratory controls the case data. Both sets of logs matter. The record should name the account used at each layer and the time of access.

Remote analysts may work from different locations. The access log should record the source address or session identifier. A session from an unexpected location may be legitimate travel or an unauthorized login. Treat it as a question, not a conclusion.

Links and tokens are not evidence items. The export produced through them is. Record the export file, its hash, and the account that created it. If a link expires, that does not affect the export already in the case file.

Encryption adds another boundary. A person may have permission to read an encrypted file without holding the key. The access log shows the read, not the content. The report must state whether the contents were examined. A hash of the encrypted file supports its integrity; it says nothing about the plaintext.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Authentication alone controls access | Authorization and permissions decide what a user may do. |
| A hash proves access was authorized | A hash covers bits; an access log records interactions. |
| Failed attempts need no logging | Failures are part of the audit trail. |
| Administrators may edit logs | Logs must be protected from the people they monitor. |
| Access control applies only to digital files | Physical rooms and containers need control too. |

## Summary

Use least privilege and role-based permissions for both physical and digital evidence. Record every interaction in a protected access log. Check identity, role, and item state before granting access. Test the control and record changes. A matching hash supports integrity after hashing; it does not prove authenticity, correct collection, or authorized access.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [Microsoft Learn: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
