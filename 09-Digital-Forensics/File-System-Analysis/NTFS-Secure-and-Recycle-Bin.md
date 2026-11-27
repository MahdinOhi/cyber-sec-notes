---
title: NTFS Secure and Recycle Bin
aliases:
  - NTFS $Secure and $SDS
  - Recycle Bin Forensics
  - SID and ACL Evidence
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
  - access-control
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS Internals
difficulty: advanced
---

# NTFS Secure and Recycle Bin

> [!info]+ Key idea
>
> NTFS stores access control information in the `$Secure` system file and deleted files in per-user `$Recycle.Bin` folders. Together they show which security identifiers owned or could access an object, and which account moved a file to the Recycle Bin. Neither artefact proves who actually opened or changed the file.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Parse a verified working copy. Record hashes, tool names, versions, and timezones. A deletion timestamp must be interpreted in the correct local timezone and must not be treated as proof of a person's action. See [[NTFS-Timestamps]] and [[File-Timestamps]].

---

## 1. Fundamentals: access control and deletion

### 1.1 Why NTFS stores security metadata

NTFS is a secure file system. Every file and directory object can carry access control information. That information says which accounts may read, write, execute, or change the object, and which accounts own it. Storing this once per unique security setting saves space. NTFS keeps a central table of security descriptors instead of repeating them in every file record.

A security descriptor is a structured record with four main parts. The owner identifier says who owns the object. The group identifier records a primary group, mainly for compatibility. The discretionary access control list, or DACL, lists who is allowed or denied access. The system access control list, or SACL, says which access attempts should be audited. An access control list, or ACL, is an ordered list of access control entries, or ACEs. Each ACE contains a security identifier, or SID, an access mask, and flags.

A SID is a value that identifies a user, group, or computer account. A typical SID has a text form such as `S-1-5-21-...-1001`, where the final number is a relative identifier, or RID, that identifies the account within a domain or machine. Well-known SIDs have fixed values for groups such as Administrators. Windows resolves a SID to a name using the Security Account Manager, or SAM, for local accounts, and using Active Directory for domain accounts.

### 1.2 Why the Recycle Bin exists

The Recycle Bin protects users from accidental deletion. When a user deletes a file through Windows Explorer using the normal delete action, the file is moved into a hidden folder instead of being removed. The move preserves the data so it can be restored. NTFS creates one Recycle Bin folder per volume and one subfolder per user SID.

The forensic value is high. The Recycle Bin keeps a copy of the original file and a small metadata file that records its original path and the time of deletion. That combination can recover content and place a deletion on a timeline. The limits are equally important. Many deletion methods bypass the Recycle Bin entirely.

### 1.3 A simple example

An examiner finds a user profile folder named with SID `S-1-5-21-...-1001`. Inside its Recycle Bin subfolder, the examiner finds `$R4k9x2.txt` and `$I4k9x2.txt`. The `$R` file contains a short note. The `$I` file records the original path `C:\Users\alice\Desktop\note.txt` and a deletion time. The supported observation is that a file with that content and path was moved to the Recycle Bin for that SID. The supported interpretation is limited to that move. The examiner cannot conclude who typed the note or when.

### 1.4 Terminology

| Term | Meaning |
|---|---|
| Security descriptor | Structured record of owner, group, DACL, and SACL |
| SID | Security identifier that names a user, group, or computer |
| RID | Relative identifier, the last part of a SID |
| ACL | Access control list, an ordered set of ACEs |
| ACE | Access control entry granting or denying rights to a SID |
| DACL | Discretionary ACL that controls access |
| SACL | System ACL that controls auditing |
| `$SDS` | Security descriptor stream inside `$Secure` |
| `$SDH` | Index that maps a descriptor hash to an offset in `$SDS` |
| `$SII` | Index that maps a security ID to an offset in `$SDS` |
| `$I` file | Recycle Bin metadata file |
| `$R` file | Recycle Bin file holding the original data |

---

## 2. Technical internals

### 2.1 The `$Secure` system file

`$Secure` is one of the NTFS system files in the root of the volume. Its MFT record number is commonly 9. Like other system files it is hidden from normal directory listings. The file has a named `$DATA` attribute called `$SDS`. The `$SDS` stream is a sequence of self-relative security descriptors stored one after another.

Each `$SDS` entry begins with a four-byte hash value computed from the security descriptor. The self-relative descriptor follows. It contains a revision byte, control flags, and offsets to the owner SID, group SID, SACL, and DACL. The SIDs and ACLs are stored inline after the header. Entries are aligned to an eight-byte boundary. A parser walks the stream entry by entry and uses the offsets to locate each component.

Two indexes make lookup faster. `$SDH` maps the four-byte hash to the byte offset of the descriptor in `$SDS`. `$SII` maps a security ID, which is the index of the descriptor in the stream, to the same offset. Newer NTFS versions use `$SII` heavily. The exact set of indexes depends on the NTFS version, so a parser must read what exists rather than assume.

### 2.2 Linking a file to its security descriptor

An MFT record's `$STANDARD_INFORMATION` attribute contains a security ID field. That number points into the `$Secure` structures. The examiner resolves it through `$SII` or through the hash to find the descriptor. The descriptor then gives the owner SID and the ACLs. This chain is how a file record becomes evidence of access control.

The diagram shows the lookup path from a file record to a resolved SID name. Each step must succeed before a name is reported.

```mermaid
flowchart TD
  A["MFT record"] --> B["Read security ID from STANDARD_INFORMATION"]
  B --> C["Look up ID in SII index"]
  C --> D["Find offset in SDS stream"]
  D --> E["Parse security descriptor"]
  E --> F["Read owner SID and ACL SIDs"]
  F --> G["Resolve SID with SAM or Active Directory"]
  G --> H["Record name with source and confidence"]
```

If the SAM hive or domain data is unavailable, the last step fails. The examiner then reports the SID without a name. Reporting a guessed name is an error.

### 2.3 SID-to-name mapping

Local account names live in the SAM registry hive. The hive contains a `Users` key with subkeys named by RID and values that hold the account name. The `Builtin` key holds built-in groups. Domain account names live in Active Directory, which is usually not part of a single workstation image. Event logs, prefetch files, and profile directories may contain SID-to-name pairs that help when the SAM hive is missing.

Well-known SIDs can be resolved without a hive because their values are fixed. For example, the Administrators group and the Everyone group have standard SIDs. An examiner should record which source resolved each name. A name from the local SAM is stronger than a name inferred from a folder path.

### 2.4 ACL evidence

From `$Secure` an examiner can learn several things.

- The owner SID of a file or folder.
- Which SIDs were allowed or denied specific rights.
- Whether a DACL is absent, which can mean full access for everyone depending on flags.
- Whether a SACL exists and what events were set to be audited.
- Whether inheritance flags were set, so child objects inherit permissions.

This is evidence of configuration and capability. It shows who could access an object. It does not show who did access it. Access actually occurring requires audit events, log entries, or file timestamps.

### 2.5 `$Recycle.Bin` structure

The folder `$Recycle.Bin` sits at the root of each NTFS volume. Inside it, Windows creates a subfolder named with the SID of each user who deletes something on that volume. For each deleted item there are two files.

- The `$R` file has a name of the form `$R` plus six random characters and the original extension. It holds the original file data.
- The `$I` file has the same six characters after `$I` and the same extension. It holds metadata.

The `$I` file is small. The widely documented version 1 layout contains a four-byte version number, an eight-byte original file size, an eight-byte deletion time stored as a Windows FILETIME, a four-byte length for the original path, and then the original path in UTF-16LE text. Windows 10 introduced a version 2 that adds an extra field. An examiner should let a maintained parser read the structure rather than hard-code offsets, because the version field changes the layout.

The deletion time in `$I` is the time the item was moved to the Recycle Bin. Windows FILETIME counts 100-nanosecond intervals since 1601-01-01 UTC, but the value written here is commonly derived from local time. The examiner must identify the timezone in effect on the machine and record the conversion. A wrong timezone shifts the result by hours.

Older Windows versions used a folder named `Recycler` and a database file named `INFO2`. An examiner may meet `INFO2` in legacy images. It stores original paths and deletion numbers in a fixed record layout.

### 2.6 Deletion flow

The diagram shows what happens on a normal Explorer deletion and where evidence remains.

```mermaid
flowchart TD
  A["User deletes file in Explorer"] --> B["Windows moves file into per-SID Recycle Bin folder"]
  B --> C["Rename original data to R-file"]
  B --> D["Create I-file with path and deletion time"]
  C --> E["Original MFT record updated or removed"]
  D --> F["Evidence of move available"]
  F --> G["Emptying bin removes both files"]
```

The move changes the directory entries and may change timestamps. The `$R` file often keeps metadata copied from the original file, but the details depend on how the move was performed. Treat the `$R` timestamps as observations to verify, not as guaranteed copies of the original timestamps.

---

## 3. Forensic analysis: supported and unsupported conclusions

### 3.1 Observation

An examiner finds a `$I` file with deletion time `2026-11-27 14:32:10` local time and original path `C:\Users\bob\Documents\report.docx`. The matching `$R` file contains a document. The parent folder name is a SID that resolves to bob through the SAM hive. These are observations with three independent sources.

### 3.2 Interpretation

The supported interpretation is that an item with that name and content was moved to the Recycle Bin of the account identified by that SID at the recorded time. The SID folder gives moderate support that the deletion happened under that account. The support is not absolute because another process could write into that folder.

### 3.3 Alternative explanations

- The file was moved to the Recycle Bin by a script running under the user's context, not by the user directly.
- The file was restored and deleted again, so the `$I` time reflects the later deletion.
- The SID folder was created by a tool that preserved the SID but not the account context.
- The `$R` data was replaced after deletion, so content and metadata do not match the original.
- The timezone was changed after deletion, shifting the interpreted time.

### 3.4 Unsupported conclusions

- An ACL that allows an account to read a file does not prove the account read it.
- An owner SID does not prove the owner created the file. Ownership can be taken by an administrator.
- A Recycle Bin deletion time does not prove when a person decided to delete the file.
- The absence of a file in `$Recycle.Bin` does not prove it was never deleted; Shift+Delete and command-line deletion bypass the bin.

### 3.5 Building a deletion timeline

Use the `$I` deletion time as one event. Add the `$R` file's own timestamps, the MFT record times of the folder, and any USN journal entries. See [[LogFile-and-USNJrnl]] and [[Timeline-Reconstruction]]. Keep each source separate until the end. If they disagree, list the disagreement rather than choosing one silently. Clock drift and timezone changes are common causes.

### 3.6 Reliability

The `$SDS` structure is reliable when parsed by a maintained tool on a clean image. It breaks if the volume was not shut down cleanly and the stream is inconsistent. The Recycle Bin is reliable for content that is still present, but it is a small and fragile store. Emptying the bin removes the files. A new deletion can reuse the same random name pattern after the old files are gone. Always record the exact folder path and file names.

---

## 4. Practical implementation: read-only parsing

All commands and code are labelled `NOT_TESTED`. Output shown is illustrative. Run them on a working copy in an authorised laboratory.

### 4.1 The Sleuth Kit: list and extract Recycle Bin files

Installation: install The Sleuth Kit from the official project or a package manager. Record the version.

```bash
fls -r -p derived-raw.img | grep -i 'recycle'
icat derived-raw.img <inode-number> > working/recycle-I-file.bin
istat derived-raw.img <inode-number>
```

Purpose. `fls -r` lists files recursively. `-p` shows the full path. `icat` extracts the contents of an inode to a working file. `istat` prints metadata for an inode. Replace `<inode-number>` with a value from `fls`; the placeholder is not a real value.

Expected output (illustrative). `fls` prints lines with a file type character, an inode, and a path such as `$Recycle.Bin/S-1-5-21-...-1001/$I4k9x2.txt`. `istat` prints timestamps, sizes, and attribute summaries.

Limitation. `icat` writes a derived file. Hash it after creation. Do not write into the evidence image directory.

### 4.2 PowerShell: read ACLs on a mounted working copy

```powershell
Get-Acl -Path 'E:\working-copy\Documents\report.docx' | Format-List Owner,Group,AccessToString,sddl
Get-Acl -Path 'E:\working-copy\Documents\report.docx' | Select-Object -ExpandProperty Access | Format-Table IdentityReference,FileSystemRights,AccessControlType,IsInherited
```

Purpose. `Get-Acl` reads the security descriptor that Windows exposes for a file. `Format-List` shows owner, group, and the access string. The second command lists individual ACEs with identity, rights, type, and inheritance. `sddl` shows Security Descriptor Definition Language text, which is compact and easy to record.

Expected output (illustrative). The owner appears as a `DOMAIN\user` string. The access table lists SIDs or names with rights such as `ReadAndExecute` and types such as `Allow`.

Risk. Mounting a working copy read-write can change last-access times. Mount read-only where the platform allows it and verify the hash afterwards. This command shows current ACLs, not historical ACLs from deleted MFT records.

### 4.3 Offline SID lookup from the SAM hive

Load the SAM hive from the image with an offline registry tool, then query the RID. The exact tool depends on the laboratory. A typical workflow uses a registry parser that can read a hive file without booting the system.

```bash
reglookup working/SAM | grep -i 'Users/000003E9'
```

Purpose. `reglookup` reads a registry hive. The grep searches for the subkey whose name is the hexadecimal RID. `000003E9` is 1001 in decimal, shown only as an example.

Expected output (illustrative). A line with the key path, value name, type, and a name string. If the key is missing, the account may have been deleted or the hive may be from a different system.

Limitation. RIDs can be reused after an account is deleted. A SAM name is therefore evidence of configuration at the time the hive was captured, not a permanent identity.

### 4.4 Parsing an `$I` file with Python

Objective: read version, original size, deletion FILETIME, and path from a copy of an `$I` file.

Dependencies: Python 3.8 or newer, standard library only. This parser handles the common version 1 layout only. Version 2 files need a different layout.

Code labelled `NOT_TESTED`:

```python
import struct
from datetime import datetime, timedelta
from pathlib import Path

def filetime_to_datetime(value):
    return datetime(1601, 1, 1) + timedelta(microseconds=value // 10)

def parse_i_file(path):
    data = Path(path).read_bytes()
    version, size, deleted_ft, name_len = struct.unpack_from("<IQII", data, 0)
    raw = data[24:24 + name_len * 2]
    original_path = raw.decode("utf-16le", "replace").rstrip("\x00")
    return version, size, filetime_to_datetime(deleted_ft), original_path

for field in parse_i_file("working/I4k9x2.txt"):
    print(field)
```

Explanation. `struct.unpack_from` reads little-endian bytes: `<` means little endian, `I` is a four-byte unsigned integer, and `Q` is an eight-byte unsigned integer. The format `<IQII` reads the four header fields in the version 1 layout. `filetime_to_datetime` converts a Windows FILETIME to a Python datetime by counting microseconds from 1601-01-01. The path bytes start at offset 24 and use UTF-16LE.

Expected output (illustrative). Four lines: a version such as `1`, an original size in bytes, a datetime in UTC form, and the original path string.

Errors and limits. A version 2 file produces a wrong path because the extra field shifts the data. Check the version before parsing. The converted datetime is in UTC by Python convention; the stored value may have been derived from local time. Apply the correct historical timezone separately and record it.

Evidence-integrity implication. The parser reads only a working copy. Its output is analytical output and must not be treated as original evidence.

---

## 5. Advanced: correlation, anti-forensics, and scale

### 5.1 Correlating ACLs with activity

Combine `$Secure` data with security event logs and the USN journal. A SACL that requests auditing only produces evidence if the audit policy was enabled and the log was retained. If the log shows an access event for a SID that also has an ACE in the DACL, the two sources support each other. If the log is missing, state that no access evidence is available. Do not infer access from configuration alone.

### 5.2 Automating SID resolution

For large images, build a SID dictionary from the SAM hive, the SECURITY hive, and any domain data supplied by the case. Resolve every SID once and store the result with its source. Reuse the dictionary across all files in the image. Record unresolved SIDs as identifiers, never as guessed names.

### 5.3 Deletion timelines at scale

A volume can contain thousands of Recycle Bin entries. Store each `$I` record with its folder SID, version, size, deletion time, and original path. Sort by deletion time after timezone conversion. Group by SID to see deletion activity per account. Correlate with USN journal records to distinguish a move into the bin from an ordinary rename. See [[Timeline-Reconstruction]] for the general method.

### 5.4 Encrypted and cloud evidence

BitLocker-protected volumes require the key before `$Secure` or `$Recycle.Bin` can be read. Decrypt to a derived working copy and hash it. Cloud sync folders may keep their own version history and deletion records; those are separate artefacts and must not be treated as NTFS Recycle Bin data. A file restored from the cloud into a Recycle Bin path can have misleading metadata.

### 5.5 Anti-forensic indicators

- `$I` files deleted while `$R` files remain, leaving content without a path.
- Owner SID changed to an administrator account to obscure original ownership.
- DACL edited to remove an audit ACE before activity.
- Recycle Bin cleared with a tool that overwrites the folder contents.
- Shift+Delete used to bypass the bin entirely.
- SAM hive modified so RIDs no longer map to the original names.

Each indicator is a hypothesis. Confirm with at least one independent source before reporting.

### 5.6 Limitations

- `$Secure` may not exist on a volume with no NTFS security usage.
- Index layouts differ across NTFS versions.
- Recycle Bin metadata is small and easily lost.
- Deletion times depend on the system clock and timezone.
- Random name characters are not unique across volumes or time.
- Domain SIDs cannot be resolved from a local SAM hive alone.
- ACLs show capability, not action.

### 5.7 Research status

Security descriptor structure is documented by Microsoft and by open-source NTFS specification projects. `$I` file layouts are documented by tool developers and have changed with Windows versions. Verify the version field before parsing and check a maintained tool's source for the current layout. Recheck timezone handling whenever the image comes from a machine in a different region.

---

## References

- [Microsoft Learn: Security Descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Access Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-27.
- [rifiuti: Windows Recycle Bin analysis tool and format notes](https://github.com/libyal/rifiuti) — Joachim Metz and contributors. Accessed 2026-11-27.
- [NTFS documentation](https://ftp.samba.org/pub/linux-ntfs/ntfsdocs/) — Linux-NTFS project. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
- [Microsoft Learn: FILETIME structure](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
