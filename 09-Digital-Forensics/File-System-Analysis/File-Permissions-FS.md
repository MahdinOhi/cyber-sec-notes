---
title: File Permissions in File Systems
aliases:
  - File System Access Control Metadata
tags:
  - digital-forensics
  - file-system-analysis
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: file-system-analysis
---

# File Permissions in File Systems

> [!info]+ Key idea
>
> Permissions are metadata that control access to files. They can show who was allowed to read or change data, but they do not prove who actually did so, and they change during ordinary administration.

## Introduction

File systems store rules about who may use a file. Unix-like systems store mode bits and owner identifiers. NTFS stores security descriptors with access control lists. FAT has only simple attribute flags and no real access control.

For an examiner, permission metadata helps answer narrow questions. Which account owned a file? Which group could write it? Was a file marked executable? These facts can support a reconstruction of access. They cannot show that a person opened or changed the file.

This note explains permission models, their on-disk storage, and their forensic use. See [[File-Attributes]] for flag fields and [[Metadata-File-System]] for the wider metadata context.

> [!note]+ Terminology
>
> Authentication establishes an identity. Authorization decides what that identity may do. Permissions are one input to authorization. A log record is a better source for what actually happened.

## Fundamentals

A permission is a rule that grants or denies an operation. Common operations are read, write, and execute. Read allows viewing content. Write allows changing content. Execute allows running a program or traversing a directory, depending on the platform.

Unix-like systems assign permissions to three classes: owner, group, and others. Each class has read, write, and execute bits. The mode field also encodes the file type. A directory uses the execute bit to allow traversal.

Ownership is recorded as numeric identifiers. The user identifier and group identifier are stored with the file. A name shown by a tool is resolved from a system database. An examiner working on an image may not have that database, so numeric identifiers are the reliable observation.

NTFS uses security descriptors. A security descriptor holds an owner security identifier, a group security identifier, a discretionary access control list, and a system access control list. Each access control entry grants or denies a specific right to a security identifier or group.

Access control lists can be inherited. A child object may receive entries from its parent directory. Explicit entries can override inherited ones. Inheritance affects how a report should describe the origin of a rule.

Permissions are separate from attributes. Attributes are flag fields such as hidden, system, read-only, or archive. Some flags affect behavior, but they are not the same as an access control list. FAT has attributes but no per-user access control.

## Technical Internals

The ext4 inode stores a 16-bit mode field. Part of the field encodes the file type, such as regular file, directory, or symbolic link. The lower bits encode permissions for owner, group, and others. Special bits control set-user-id, set-group-id, and sticky behavior.

Set-user-id and set-group-id bits change privilege when a program runs. The sticky bit on a directory restricts deletion of files to their owners. These bits matter in security analysis because they can elevate privileges. Their presence is an observation; misuse requires separate evidence.

ext4 can store extended attributes in separate blocks referenced by the inode. POSIX access control lists are stored as extended attributes. An examiner needs the extended-attribute blocks to see the full access rule set. A parser that reads only mode bits reports an incomplete picture.

NTFS stores security descriptors in the `$Secure:$SDS` stream. File records hold a security identifier or a reference to a descriptor. Each access control entry contains a type, flags, rights mask, and a security identifier. Rights masks differ by object type. Auditing entries live in the system access control list and control what events are logged.

Windows derives effective access by evaluating the access control list in order. Deny entries and allow entries interact with inheritance and group membership. Determining effective access on an image requires the account context of the host, which may not be available. Report the stored rules, not a guess about a person's effective rights.

FAT directory entries hold an attribute byte. Bits mark read-only, hidden, system, volume label, directory, and archive. There are no user or group fields. Any statement about who could read a FAT file must come from other evidence, such as an operating system configuration or an application record.

Ownership identifiers can be reused. A user identifier that belonged to one account may later belong to another after account deletion and recreation. A name resolved from a current database may be wrong for an older file. Record numeric identifiers first and note the resolution source.

## Forensic Analysis

Begin with the stored rule, not the displayed name. Record numeric identifiers and security identifiers. Record the raw access control entries where available. Resolve names only as a secondary step and state which database supplied the resolution.

Ask whether the permission supported an event. A file writable only by one account is consistent with that account changing it, but does not prove it. Other paths exist: an administrator, a service running with elevated rights, a compromised process, or a restored copy. List alternatives.

Look for permission changes. A mode that differs from similar files may indicate deliberate action or a normal installation. In NTFS, an unusual owner or a deny entry added late in the list may indicate an administrative change. Timestamps on the metadata record can bracket the change, subject to clock limits.

Compare with executable and special bits. An executable bit on a script in a user directory may be ordinary. A set-user-id bit on an unexpected binary deserves review. Both can arise from legitimate installation. Correlate with application and process evidence before treating either as malicious.

Access control lists interact with auditing. A system access control list may show that access attempts should generate log events. If no matching log exists, the cause may be log rotation, disabled auditing, or an event that did not match the rule. Absence of a log is not proof that no access occurred.

State limits in every report. Permissions show allowed operations. They do not show actual operations. They do not identify a human. They can be changed after the event under examination. They are supportive context, not direct evidence of action.

## Practical Implementation

The following commands are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# Read inode mode and ownership
istat case-image.dd 2048
```

Purpose: show the mode field and numeric owner and group identifiers. Expected output is a labeled record. Resolve names only after recording the numeric values.

```bash
# List files with their metadata references
fls -r -p case-image.dd > output/paths.txt
```

Purpose: build a path list for targeted permission review. Expected output is one line per entry. Combine with `istat` for selected files.

```bash
# Parse mode bits from a numeric value
stat -c '%a %u %g %n' synthetic-file.txt
```

Purpose: display octal permissions and numeric identifiers for a local synthetic file. This command inspects a lab host file, not evidence. Expected output is one line. Use it to practice reading mode values before applying the concepts to an image.

A Python helper can decode a Unix mode value.

```python
# Decode a Unix mode value into type and permission bits. NOT_TESTED.
def decode_mode(mode: int) -> dict:
    file_types = {
        0o100000: "regular file",
        0o040000: "directory",
        0o120000: "symbolic link",
    }
    kind = file_types.get(mode & 0o170000, "other")
    permissions = {
        "owner": (mode >> 6) & 0o7,
        "group": (mode >> 3) & 0o7,
        "others": mode & 0o7,
    }
    return {"type": kind, "permissions": permissions}

print(decode_mode(0o100755))
print(decode_mode(0o040700))
```

Objective: separate type bits from permission bits. Dependencies: Python 3 standard library. Installation: system Python. Structure: a function using masks and shifts. Key detail: 0o170000 isolates the file type. Execution: run in a scratch directory. Expected output: two dictionaries. Error handling: invalid types are reported as other. Evidence integrity: no image is touched. Limitations: the function does not decode special bits or NTFS descriptors.

## Advanced Perspectives

Large environments require a permission inventory. Record for each file the numeric owner, group, raw mode, special bits, extended attributes present, and any parsed access control entries. Add the source structure and parser version.

NTFS effective-access analysis needs account context. Group memberships, nested groups, and disabled accounts change the result. If the host is unavailable, report stored rules only. Do not compute an effective right and present it as fact.

Permission changes can be correlated with metadata times. The change time in an inode or the `$STANDARD_INFORMATION` change time in NTFS may reflect a permission edit. Compare with directory times and journal records. Clock drift still applies.

Encrypted volumes hide permission metadata until unlock. The container header remains visible. After unlock with a known key, permissions are part of the decrypted view and must be labeled as derived. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include owner changes on many files, unusual deny entries, and set-user-id bits on unexpected executables. Each has legitimate explanations. Report indicators with alternatives.

Research focuses on reconstructing access control histories from security descriptor version changes, on correlating permission edits with log events, and on validating parsers across Windows versions. New methods should be measured against generated datasets.

## Summary

Permissions are stored rules about allowed operations. Unix-like systems use mode bits and identifiers. NTFS uses security descriptors and access control entries. FAT has only flags. These rules support narrow statements about access opportunity, not claims about who acted. Record raw values first, resolve names second, and state alternatives.

Continue with [[File-Attributes]] for flag fields, [[Metadata-File-System]] for record layout, and [[File-Timestamps]] for the time fields that bracket permission changes.

## Worked Access-Control Example

The example below is invented for teaching. It shows what permission metadata can and cannot support.

An examiner has a synthetic image with two files in the same directory. File A is owned by numeric user identifier 1000 and has mode 0644. File B is owned by numeric user identifier 1000 and has mode 0600. Both are regular files. The examiner records the raw numeric identifiers before resolving any names.

A local account database maps identifier 1000 to a lab account. The examiner records that resolution as a secondary step and names the database used. She does not conclude that the lab account created either file. The files may have been copied from another system where the same numeric identifier belonged to someone else.

File B is readable only by its owner. That supports a statement about allowed operations. It does not prove that only the owner read it. An administrator, a service with elevated rights, or a process running as the owner could have read it. The examiner lists these alternatives in the report.

File A has a mode that allows others to read. That explains why an application without special rights could open it. It does not prove that any application did. For evidence of opening, the examiner would need an access log or a file access time interpreted with care.

The examiner then looks at a third file with mode 4755. The set-user-id bit is set on an executable. That is a security-relevant observation. It could be part of a legitimate installation. It could also be a privilege escalation mechanism. The examiner records the bit and checks the file path against known software. Without corroboration, no claim about misuse appears in the report.

### Resolving Identifiers

Numeric identifiers are the primary observation. Names are a resolution. This order matters because databases change. An account deleted after the event may no longer resolve. An account recreated with the same identifier may resolve to a different person.

A report should include the numeric value, the resolved name, and the source of the resolution. If no database is available, write unresolved. Do not guess a name from a directory path or a file owner string in content.

### NTFS Descriptors in Practice

NTFS security descriptors are more complex than mode bits. An examiner records the owner security identifier, the group security identifier, and each access control entry. Each entry includes its type, rights mask, and trustee. Inheritance flags show where an entry came from.

Effective access depends on group membership and on the order of allow and deny entries. If the host account database is unavailable, effective access cannot be computed reliably. Report the stored entries and stop. A guessed effective right can mislead a reviewer more than no statement at all.

### Auditing Interaction

The system access control list controls which access attempts generate events. If a file has auditing entries, an examiner may expect matching log records. Missing records can result from disabled auditing, log rotation, or an event that did not match the rule. The absence of a log does not prove that access did not occur.

Correlate carefully. A log event and a permission rule can support the same sequence when times and subjects agree. When they disagree, list clock drift, timezone error, and incomplete logs as causes.

### Common Mistakes

A common mistake is treating permissions as history. Permissions describe rules, not events. A second mistake is resolving identifiers without recording the source. A third is describing an unusual bit as malicious without checking normal software behavior. A fourth is ignoring inheritance and misstating where a rule came from.

A short checklist helps. Record raw values. Record the source structure. Resolve names as a separate step. State allowed operations, not actual operations. List alternatives. Add a corroborating source before any claim about action.

## Questions and Answers

Can permissions prove who opened a file? No. They describe allowed operations. They say nothing about actual operations. Use an access log, a process record, or a corroborating artifact for action claims.

Why record numeric identifiers before names? Names come from a database that can change. An identifier deleted and recreated may resolve to a different person. The number in the metadata record is the primary observation. A resolved name is a secondary step with a named source.

How do I report an access control list entry? Record its type, rights mask, trustee, and inheritance flags. State which tool parsed it. If effective access cannot be computed because group membership is unknown, say so rather than guessing.

Do inherited rules differ from explicit rules? Yes. An inherited entry comes from a parent object. An explicit entry was set on the object. Both affect access. Report the origin because it can explain why a rule exists.

What does a set-user-id bit mean? On Unix-like systems it can change privilege when an executable runs. Many legitimate programs use it. Report the bit and check the file path against known software before suggesting misuse.

Can FAT files have per-user permissions? No. FAT stores only attribute flags. Any statement about who could read a FAT file must come from operating system configuration or other records. The file system itself cannot answer that question.

How do permissions affect timeline work? A metadata change time can move when permissions change. Compare it with content modification time and with journal records. A change time newer than a modification time may indicate a permission edit or a copy.

What if the account database is unavailable? Report unresolved identifiers. Do not infer a name from a home directory path or a document author string. Those clues are separate artifacts with their own uncertainty.

Why list alternatives for an unusual permission? Because legitimate installation and administration produce the same patterns. A report that offers alternatives is stronger than one that asserts intent without support.

## Practice Scenarios

A learner creates three synthetic files with modes 0644, 0600, and 0755. She records each raw mode and decodes the owner, group, and other bits. She then resolves the numeric owner identifier to a local account name and labels that step as a resolution. The exercise separates stored values from derived labels.

A second learner changes only the group bit of one file and reads the inode again. Modification time stays the same while change time moves. The learner reports a metadata change with no content change. That distinction matters when an examiner asks whether a file was edited.

A third learner examines an NTFS file with an explicit deny entry placed after an inherited allow entry. She records both entries with their trustees and inheritance flags. Because group membership is unknown, she does not compute effective access. The report states the stored rules and stops there.

A fourth learner finds a file with a set-user-id bit. She checks the path against installed software and finds that it belongs to a standard utility. She reports the bit without suggesting misuse. In a second case the bit belongs to an unexpected executable in a user directory, and she lists possible causes without asserting intent.

A fifth learner tries to explain why an application could not write to a file. Permissions are one possibility, but so are an immutable attribute, a read-only mount, and application policy. She lists all four and looks for corroboration before choosing one.

A final rule covers scope. Permission metadata belongs in the access section of a report, not in the action section. It answers who was allowed. It does not answer who did. When action claims are needed, point to logs, process records, or other artifacts that record events. Keeping these questions apart prevents a supportive detail from becoming an unsupported conclusion.

Keep the raw identifiers in the case record even when a friendly name is available. The name helps a reader. The number preserves the observation.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [Microsoft access control documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-27.
- [Microsoft FILETIME and security identifier documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
