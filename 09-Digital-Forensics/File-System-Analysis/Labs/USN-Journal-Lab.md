---
title: USN Journal Lab
aliases:
  - NTFS Change Journal Lab
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: advanced
---

# USN Journal Lab

> [!info]+ Key idea
>
> In this lab you generate file changes on a disposable NTFS volume, acquire the volume as an image, and parse the `$J` stream of `$UsnJrnl`. You will use reason flags and USN order to describe a change sequence without claiming who acted.

---

## Lab Title

NTFS Update Sequence Number Journal Examination


## Objective

The objective of this lab is to practice usn journal on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. You need Windows administrative commands, Linux command-line skills, and basic Python. You should complete the MFT Record Lab first.

## Estimated Completion Time

Four to six hours. Add time if you are unfamiliar with `diskpart` or with mounting a virtual hard disk.

## Learning Objectives

After completing this lab you can:

1. Create a disposable NTFS virtual hard disk in a Windows laboratory virtual machine.
2. Enable and query the USN journal with documented commands.
3. Generate a controlled sequence of create, rename, and delete events.
4. Acquire the virtual hard disk as a forensic image without altering its content.
5. Extract the `$J` and `$Max` streams from `$UsnJrnl`.
6. Parse USN version 2 records and decode reason flags.
7. Order changes by USN value and compare with timestamps.
8. State what the journal supports and what it does not support.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization asks you to examine a synthetic NTFS volume. The volume was created in a Windows virtual machine. A script generated a file, renamed it, and deleted it. The organization wants to know whether the change journal records those actions and in what order. No real personal data is involved.

You are the examiner. You must not modify the evidence after acquisition. You must report the sequence as file system events, not as actions by a named person.

## Evidence Description

The evidence is a virtual hard disk (VHD) containing one NTFS volume with a USN journal. The journal contains records written by the create, rename, and delete operations. Each record carries a file reference, a parent reference, a USN value, a timestamp, and reason flags.

The VHD is a synthetic image created in this lab. It contains no real user data. The volume label and file names are clearly synthetic. The image is a snapshot after the operations finished.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-003 |
| Evidence identifier | EV-FSA-2026-003-USN |
| Virtual disk file name | usn_lab.vhd |
| Original location | Windows lab VM `D:\lab\` |
| Working copy location | Linux analysis VM `/cases/.../working/` |
| Output location | Linux analysis VM `/cases/.../output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of Windows lab VM | Record offset from UTC |
| Timezone of Linux analysis VM | Record offset from UTC |
| Acquisition method | Copy of a shut-down virtual hard disk |
| Hash algorithm | SHA-256 |
| Hash value | Record after copy |
| Verification status | Record after verification |

## Authorization and Scope

Use two disposable virtual machines. Do not attach the VHD to a real system. Do not enable or query a journal on a production volume. Do not run `fsutil usn deletejournal` on anything except the disposable lab disk.

The scope is journal interpretation. You are not asked to recover file content, analyze memory, or attribute actions to a person. If you extend the lab, create a new VHD.

## Required Software

1. Windows virtual machine with administrative access and NTFS on a disposable disk.
2. Windows commands: `diskpart`, `fsutil`, PowerShell.
3. Linux virtual machine with The Sleuth Kit, Python 3.9 or newer, and `sha256sum`.
4. A shared folder or secure copy method to move the VHD to the analysis VM.
5. A text editor.

Record the Windows build and the Linux distribution.

## Tool Versions

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Windows build | `winver` | Windows 11 22H2 | Record |
| `fsutil` | `fsutil /?` | built-in | Record |
| `diskpart` | `diskpart /?` | built-in | Record |
| `mmls` | `mmls -V` | 4.12.0 | Record |
| `fls` | `fls -V` | 4.12.0 | Record |
| `icat` | `icat -V` | 4.12.0 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Windows lab VM"] --> B["Create disposable VHD"]
  B --> C["Format NTFS and enable USN journal"]
  C --> D["Generate create rename delete events"]
  D --> E["Detach VHD and shut down VM"]
  E --> F["Copy VHD to Linux analysis VM"]
  F --> G["Hash original and create working copy"]
  G --> H["Locate $UsnJrnl with fls"]
  H --> I["Extract $J and $Max streams"]
  I --> J["Parse records with Python"]
  J --> K["Report ordered sequence"]
```

The diagram shows two environments. Evidence generation happens on a disposable Windows VM. All parsing happens on a Linux working copy.

## Dataset Source

The dataset is a synthetic NTFS VHD created locally in the Windows lab VM. It contains only short synthetic text generated by the setup commands. No third-party dataset or real personal data is used.

For comparison, public training images exist at NIST CFReDS and Digital Corpora. Verify availability and licensing before use. Do not substitute a public image for the synthetic one in this exercise.

## Dataset Licensing Information

The VHD and its contents are original synthetic data generated by the learner. No external personal data or copyrighted document is included. The learner controls its use. Windows and Linux tools are licensed by their vendors or projects. Verify current terms on official pages. This lab does not grant rights to third-party data or software.

## Setup Instructions

Perform the Windows steps in an administrator PowerShell session on the disposable VM.

1. Create a fixed VHD of 512 megabytes with `diskpart`.
2. Attach the VHD, create a partition, format it as NTFS, and assign drive letter E.
3. Create the journal with `fsutil usn createjournal`.
4. Query the journal and record the first and next USN values.
5. Create a directory and a file, rename the file, then delete it.
6. Query the journal again and record the new values.
7. Detach the VHD and shut down the Windows VM.
8. Copy the VHD to the Linux analysis VM.
9. Hash the copy and create a working copy.
10. Identify the partition offset and parse with `fls`.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

The VHD becomes evidence when the Windows VM shuts down. After copying it to the analysis VM, hash it twice and record both values. Create a working copy and perform all parsing against that copy. Never attach the original VHD read-write after acquisition. Do not run journal commands on the original copy in the analysis VM.

Record the timezone of both virtual machines. A USN timestamp depends on the Windows system clock. The Linux timezone affects display only.

## Step-by-Step Procedure

1. Record both case identifiers and timezones.
2. Create and format the VHD.
3. Enable the journal and record `queryjournal` output.
4. Generate create, rename, and delete events in sequence.
5. Query the journal again and record the change in USN values.
6. Detach the VHD and shut down the Windows VM.
7. Copy the VHD to the analysis VM and hash it.
8. Create a working copy and verify its hash.
9. Determine the partition offset with `mmls`.
10. Use `fls` to find the `$UsnJrnl` record number.
11. Extract `$J` and `$Max` with `icat -n`.
12. Parse the `$J` stream with Python and decode reason flags.
13. Build an ordered table of changes and write a finding.

## Commands and Code

Windows setup commands.

```powershell
# Purpose: create and format a disposable NTFS VHD
diskpart
create vdisk file=D:\lab\usn_lab.vhd maximum=512 type=fixed
select vdisk file=D:\lab\usn_lab.vhd
attach vdisk
create partition primary
format fs=ntfs label=USNLAB quick
assign letter=E
exit
```

Purpose: `diskpart` creates a fixed-size virtual disk and attaches it. `create partition primary` makes a partition. `format fs=ntfs` creates the file system. `assign letter=E` gives a drive letter.

Privileges: administrator. Expected output is a series of status lines. Errors include a file that already exists and a VHD that is already attached.

```powershell
# Purpose: enable and query the USN journal on the disposable volume
fsutil usn createjournal m=1048576 a=32768 E:
fsutil usn queryjournal E:
New-Item -ItemType Directory -Path E:\docs
Set-Content -Path E:\docs\first.txt -Value "synthetic usn test"
Rename-Item -Path E:\docs\first.txt -NewName renamed.txt
Remove-Item -Path E:\docs\renamed.txt
fsutil usn queryjournal E:
```

Purpose: `createjournal` sets maximum size and allocation size in bytes. `queryjournal` prints journal parameters. The PowerShell commands generate a controlled change sequence. The second query shows that the next USN value increased.

Errors include insufficient privileges and a journal that already exists. Limitation: the exact reason flags depend on the Windows version.

Detach the VHD before copying.

```powershell
diskpart
select vdisk file=D:\lab\usn_lab.vhd
detach vdisk
exit
```

Linux analysis commands.

```bash
mkdir -p /cases/CASE-FSA-2026-003/{original,working,output}
cp /mnt/share/usn_lab.vhd /cases/CASE-FSA-2026-003/original/usn_lab.img
cd /cases/CASE-FSA-2026-003/original
sha256sum usn_lab.img | tee /cases/CASE-FSA-2026-003/output/original.sha256
cp usn_lab.img /cases/CASE-FSA-2026-003/working/usn_working.img
sha256sum /cases/CASE-FSA-2026-003/working/usn_working.img

mmls /cases/CASE-FSA-2026-003/working/usn_working.img
fls -r -p /cases/CASE-FSA-2026-003/working/usn_working.img > /cases/CASE-FSA-2026-003/output/fls.txt
```

Purpose: copy, hash, and locate the partition. `mmls` reports partition offsets. If the NTFS partition does not start at byte zero, add `-o <sector_offset>` to TSK commands. Expected output includes a partition table and a name list containing `$UsnJrnl`.

Extract the journal streams. Replace `<record>` with the number reported by `fls`.

```bash
icat -n '$J' /cases/CASE-FSA-2026-003/working/usn_working.img <record> > /cases/CASE-FSA-2026-003/output/usn_J.bin
icat -n '$Max' /cases/CASE-FSA-2026-003/working/usn_working.img <record> > /cases/CASE-FSA-2026-003/output/usn_Max.bin
```

Purpose: extract the two named streams. `-n` selects a stream by name. Expected output is two binary files. Errors include a wrong record number or a wrong stream name.

Python parser for version 2 records.

```python
# Objective: parse USN version 2 records from the $J stream
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

data = Path("/cases/CASE-FSA-2026-003/output/usn_J.bin").read_bytes()
REASONS = {
    0x01: "DATA_OVERWRITE", 0x02: "DATA_EXTEND", 0x04: "DATA_TRUNCATION",
    0x20: "CLOSE", 0x40: "RENAME_OLD_NAME", 0x80: "RENAME_NEW_NAME",
    0x100: "INDEXABLE_CHANGE", 0x200: "BASIC_INFO_CHANGE",
    0x8000: "STREAM_CHANGE",
}
pos = 0
while pos + 66 <= len(data):
    length = struct.unpack_from("<I", data, pos)[0]
    if length < 66 or pos + length > len(data):
        print("invalid_length_at", pos)
        break
    major, minor = struct.unpack_from("<HH", data, pos + 4)
    file_ref = struct.unpack_from("<Q", data, pos + 8)[0]
    usn = struct.unpack_from("<q", data, pos + 24)[0]
    reason = struct.unpack_from("<I", data, pos + 40)[0]
    name_len = struct.unpack_from("<H", data, pos + 60)[0]
    name_off = struct.unpack_from("<H", data, pos + 62)[0]
    name = data[pos + name_off:pos + name_off + name_len].decode("utf-16-le", errors="replace")
    labels = [text for bit, text in REASONS.items() if reason & bit]
    print("usn", usn, "record", file_ref & 0xFFFFFFFFFFFF,
          "name", repr(name), "reasons", labels)
    pos += length
```

The script walks records by length, unpacks fixed fields, decodes the name, and maps reason bits to labels. Interpretation: adjacent USN values show order. A rename pair should share a file reference. Limitation: timestamp conversion is not shown and must be added with a documented timezone.

## Expected Output

The following output is illustrative and was not captured from a real run.

The second `fsutil usn queryjournal` should show a larger next USN value than the first. The difference confirms that records were written.

The `fls` output should include a line containing `$UsnJrnl` under `$Extend`.

The Python parser should print lines similar to the following text.

```text
usn 42 record 19 name 'first.txt' reasons ['DATA_EXTEND', 'CLOSE']
usn 43 record 19 name 'renamed.txt' reasons ['RENAME_OLD_NAME', 'RENAME_NEW_NAME']
usn 44 record 19 name 'renamed.txt' reasons ['INDEXABLE_CHANGE']
```

Your flags and values will differ. Do not treat these values as captured evidence.

## Technical Explanation

`$UsnJrnl` is a file in the `$Extend` directory. It has two named streams. `$J` holds change records. `$Max` holds journal limits. Version 2 records carry a file reference, parent reference, USN value, timestamp, reason flags, and name. Each record states its own length, so a parser can walk the stream.

USN values increase. They give an internal order that is more reliable than wall-clock time when clocks are wrong. Reason flags describe what changed. A rename often produces two records. A delete often produces indexable change and basic information change records, but the exact pattern depends on the Windows version.

The journal does not store file content. It does not identify a person. It records file system events. The examiner must use other sources for identity and content.

### Extended Notes on Journal Interpretation

The `fsutil usn createjournal` command takes a maximum size and an allocation size in bytes. A larger maximum size keeps more history. A larger allocation size reduces the frequency of journal extension. In this lab the values are small enough to keep the image compact. On a real volume the journal may be much larger. Record the values you used because they determine how much history the image can hold.

The two `queryjournal` outputs are important evidence. The first establishes the state before the test operations. The second shows the state after. A change in the next USN value confirms that records were written. A change in the first USN value suggests that older records were consumed or truncated. Record both outputs with their dates and times.

When extracting named streams with `icat`, the name must match exactly. The stream name `$J` includes the dollar sign. Quote the name in the shell so that it is passed literally. A wrong name produces an empty file or an error. Check the size of the extracted file before parsing. An empty `$J` file means the journal was not enabled or the wrong record was used.

USN reason flags are bitmasks. A record can carry several flags. Do not translate a bitmask into a single verb such as delete. A rename pair carries two records with different flags. A write may produce data overwrite and close records. A close record alone does not prove deletion. The examiner should list the decoded flags exactly and avoid simplifying them.

The file reference in a USN record combines a record number and a sequence number. Your parser should print both. If a record number resolves to a file with a different sequence number, the USN record refers to an older version of that slot. This is a useful sign of record reuse. It also explains why a name in the journal may not appear in the current file tree.

The partition offset matters. A VHD created by Windows usually contains a partition table. `mmls` reports the starting sector of the NTFS partition. TSK commands accept an offset option in sectors. Without it, `fls` reads the wrong bytes. Record the offset you used with every command.

### Comparing USN Time With FILETIME

The timestamp in a USN record is a Windows FILETIME value in UTC. Your Python parser did not convert it. Add a conversion step and record the timezone used for display. Compare the converted value with the times shown by `istat` for the same file reference. A small difference is expected because a rename and a content write are different events. A large difference suggests a clock change or a parser error. State which explanation you favor and why.

## Evidence Interpretation

| Statement | Category | Basis |
|---|---|---|
| USN values increased between queries | Observation | `queryjournal` output |
| A rename produced two records with the same file reference | Interpretation | Reason flag pattern |
| A person intentionally hid the file | Assumption | Not supported by journal data |
| The event occurred at the displayed local time | Assumption | Clock accuracy not verified |

Report the sequence as create, rename, then delete. Describe the evidence for each step. State that the timestamp is a file system value in UTC and that the display timezone is recorded.

## Alternative Explanations

The same reason flags can be produced by an application that renames temporary files. A delete can be a normal cleanup operation. A gap in USN values can result from journal wrap, from records consumed by other processes, or from an image taken after additional activity. A missing journal can result from the feature being disabled on the volume.

If two tools report different flags, check the record version and the tool's mapping table.

## Validation Procedure

1. Confirm that the original VHD hash is unchanged after analysis.
2. Confirm that the working copy hash matches the original.
3. Confirm that `queryjournal` values increased after the operations.
4. Confirm that `$J` and `$Max` were extracted from the same record.
5. Confirm that each parsed record length is valid and that names decode as Unicode.
6. Confirm that the rename records share a file reference.
7. Confirm that the USN order matches the known setup order.
8. Record tool versions and timezones.

A matching hash supports integrity. It does not prove authenticity.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The journal is small and covers only a few events. The exact reason flags vary by Windows version. The exercise does not cover wrap conditions or journal deletion. Timestamps depend on the system clock. Live journal commands were run before acquisition and are part of the synthetic scenario. All output shown is illustrative.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Confirm the VHD is detached from the Windows VM.
2. Keep the original VHD and hash manifest.
3. Archive derived streams and scripts under the output directory.
4. Do not delete case records.
5. Shut down both virtual machines after saving notes.
6. Remove temporary mount points if any.

## Review Questions

1. What is the difference between `$J` and `$Max`?
2. Why are USN values more reliable than timestamps for ordering?
3. What does a `RENAME_NEW_NAME` flag tell you?
4. Why does a journal not prove who acted?
5. How would a wrap condition affect the timeline?
6. What alternative explanations exist for a delete pattern?
7. Why must the original VHD never be attached read-write after acquisition?

## References

- [USN journal overview](https://learn.microsoft.com/en-us/windows/win32/fileio/usn-journal) — Microsoft Learn. Accessed 2026-11-27.
- [USN_RECORD_V2 structure](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2) — Microsoft Learn. Accessed 2026-11-27.
- [fsutil usn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-usn) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
