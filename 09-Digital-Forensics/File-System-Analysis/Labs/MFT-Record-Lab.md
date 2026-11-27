---
title: MFT Record Lab
aliases:
  - MFT Record Examination Lab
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
difficulty: intermediate
---

# MFT Record Lab

> [!info]+ Key idea
>
> In this lab you extract MFT records from a synthetic NTFS image, validate their headers, decode their attributes, and compare an allocated record with a deleted one. You will record which bytes support each conclusion.

---

## Lab Title

MFT Record Parsing and Deleted Record Comparison


## Objective

The objective of this lab is to practice mft record on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with hexadecimal notation and basic Python. You do not need to understand data runs before starting.

## Estimated Completion Time

Three to four hours. Add an hour if you write your own parser instead of using the provided example.

## Learning Objectives

After completing this lab you can:

1. Extract a specific MFT record from a working copy.
2. Identify and explain the signature, fixup array, sequence number, and flags fields.
3. Distinguish an allocated record from a deleted record.
4. Walk a record's attribute chain and identify `$STANDARD_INFORMATION` and `$FILE_NAME`.
5. Explain why two timestamp sets exist in one record.
6. Validate a carved candidate with structural checks.
7. Record observations, interpretations, and assumptions separately.
8. State limitations created by record reuse and storage media.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization provides a synthetic NTFS image with three files. One file was deleted during setup. The exercise asks you to compare the record of an allocated file with the record of the deleted file. You must explain which fields prove allocation state and which fields only suggest a history.

The image contains no real personal data. All names and content are synthetic. You work in a disposable laboratory environment.

## Evidence Description

The evidence is a raw NTFS image of 64 megabytes. It contains a root text file, a subdirectory, two files in that subdirectory, and one deleted file. The setup creates files with short text strings so that data is resident in the MFT records. This makes attribute parsing easy to observe.

MFT records in the image are 1024 bytes. Record numbers for user files begin at 16. The deleted file occupies a record whose in-use flag is clear. Its attributes usually remain readable.

The image is a snapshot created by the setup script. It is not a real case image.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-002 |
| Evidence identifier | EV-FSA-2026-002-MFT |
| Image file name | ntfs_mft_lab.img |
| Original location | `/cases/CASE-FSA-2026-002/original/` |
| Working copy location | `/cases/CASE-FSA-2026-002/working/` |
| Output location | `/cases/CASE-FSA-2026-002/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of collector | Record offset from UTC |
| Acquisition method | Locally generated synthetic image |
| Hash algorithm | SHA-256 |
| Hash value | Record after creation |
| Verification status | Record after verification |

## Authorization and Scope

Use only a disposable virtual machine or a local laboratory directory. Do not point commands at a real disk or system volume. Do not mount the original image read-write. Do not run recovery tools that write output into the evidence directory.

The scope is record-level analysis. You are not asked to recover file content from clusters, analyze the change journal, or examine a real system. If you want to extend the exercise, create a second synthetic image.

## Required Software

1. Linux virtual machine with at least 2 GB free space.
2. `ntfs-3g` tools and `mount` privileges.
3. The Sleuth Kit for `fls`, `istat`, `icat`, and `fsstat`.
4. Python 3.9 or newer.
5. `xxd` for viewing raw bytes.
6. `sha256sum` for hashing.
7. A text editor.

Install with the package manager of your distribution. Record your distribution and version.

## Tool Versions

Record actual versions. Example values are illustrative.

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `mkfs.ntfs` | `mkfs.ntfs -V` | 2022.10.3 | Record |
| `fls` | `fls -V` | 4.12.0 | Record |
| `istat` | `istat -V` | 4.12.0 | Record |
| `icat` | `icat -V` | 4.12.0 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Synthetic NTFS image"] --> B["Hash original"]
  B --> C["Verified working copy"]
  C --> D["fls to find record numbers"]
  D --> E["icat to extract allocated record"]
  D --> F["icat to extract deleted record"]
  E --> G["Parse header and attributes"]
  F --> G
  G --> H["istat to cross-check"]
  H --> I["Comparison table"]
```

The diagram shows that record numbers come from `fls`. Raw records come from `icat`. Header and attribute parsing are cross-checked with `istat`.

## Dataset Source

The dataset is a synthetic NTFS image created locally in this lab. It is generated from empty space and short text strings. No third-party dataset or real personal data is used.

For comparison only, NIST CFReDS and Digital Corpora offer training images. Verify availability and licensing on their official pages before use. Do not mix public images into this exercise.

## Dataset Licensing Information

The image is original synthetic data generated by the learner. No external data or copyrighted content is included. The learner controls its use. Tool licenses are separate. The Sleuth Kit, ntfs-3g, and Python are open-source projects with their own terms. Verify current terms on official project pages.

## Setup Instructions

1. Create case directories and a command log.
2. Create a 64 megabyte raw image and format it as NTFS.
3. Mount the image through a loop device.
4. Create a root file, a subdirectory, two files, then delete one.
5. Unmount the image.
6. Hash the original and create a verified working copy.
7. Use `fls` to find the record number of each file.
8. Extract the allocated and deleted records with `icat`.
9. Run the Python parser on both records.
10. Cross-check with `istat`.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

After unmounting, treat the original image as evidence. Never mount it read-write and never write output into its directory. Create the working copy and verify its hash before analysis. Keep extracted records and scripts in the output directory.

If a command fails, make a new working copy. Do not repair the original image. Record each command and its result in the command log.

## Step-by-Step Procedure

1. Record case and evidence identifiers.
2. Create and format the synthetic image.
3. Create and delete files, then unmount.
4. Hash the original twice and create the working copy.
5. Run `fls -r -p -d` and identify one allocated and one deleted record.
6. Extract each raw record with `icat`.
7. Run the Python parser on each record and record header fields.
8. Decode the attribute chain and identify type codes 0x10 and 0x30.
9. Compare the two records in a table.
10. Run `istat` on both records and note agreement or disagreement.
11. Write a finding with observation, interpretation, and assumption columns.

## Commands and Code

Create the image.

```bash
mkdir -p /cases/CASE-FSA-2026-002/{original,working,output}
cd /cases/CASE-FSA-2026-002/original
dd if=/dev/zero of=ntfs_mft_lab.img bs=1M count=64 status=none
mkfs.ntfs -f ntfs_mft_lab.img
mkdir -p /mnt/mft_lab
mount -o loop ntfs_mft_lab.img /mnt/mft_lab
printf 'allocated record content\n' > /mnt/mft_lab/keep.txt
mkdir -p /mnt/mft_lab/docs
printf 'first document\n' > /mnt/mft_lab/docs/first.txt
printf 'deleted document\n' > /mnt/mft_lab/docs/gone.txt
rm /mnt/mft_lab/docs/gone.txt
umount /mnt/mft_lab
```

Purpose: produce an image with one known deleted file. `printf` writes short content so `$DATA` is resident. `rm` clears the in-use flag for `gone.txt`.

Privileges: root or `sudo` for mount operations. Expected output is silent. Errors include a busy loop device and insufficient privileges.

Preserve and parse.

```bash
cd /cases/CASE-FSA-2026-002/original
sha256sum ntfs_mft_lab.img | tee /cases/CASE-FSA-2026-002/output/original.sha256
cp ntfs_mft_lab.img /cases/CASE-FSA-2026-002/working/ntfs_working.img
sha256sum /cases/CASE-FSA-2026-002/working/ntfs_working.img

fls -r -p -d /cases/CASE-FSA-2026-002/working/ntfs_working.img > /cases/CASE-FSA-2026-002/output/fls.txt
icat /cases/CASE-FSA-2026-002/working/ntfs_working.img 16 > /cases/CASE-FSA-2026-002/output/record_16.bin
icat /cases/CASE-FSA-2026-002/working/ntfs_working.img 19 > /cases/CASE-FSA-2026-002/output/record_19.bin
istat /cases/CASE-FSA-2026-002/working/ntfs_working.img 19 > /cases/CASE-FSA-2026-002/output/istat_19.txt
```

Purpose: hash, copy, list names, and extract records. Replace record numbers 16 and 19 with the numbers reported by `fls` on your image.

Python parser for a raw record.

```python
# Objective: print header fields and attribute types of two MFT records
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

BASE = Path("/cases/CASE-FSA-2026-002/output")

def parse(path):
    record = path.read_bytes()[0:1024]
    signature = record[0:4]
    usa_off, usa_cnt = struct.unpack_from("<HH", record, 4)
    sequence = struct.unpack_from("<H", record, 16)[0]
    links = struct.unpack_from("<H", record, 18)[0]
    first = struct.unpack_from("<H", record, 20)[0]
    flags = struct.unpack_from("<H", record, 22)[0]
    used = struct.unpack_from("<I", record, 24)[0]
    attr_types = []
    offset = first
    while offset + 16 <= used and offset + 16 <= 1024:
        attr_type, attr_len = struct.unpack_from("<II", record, offset)
        if attr_len < 16 or offset + attr_len > 1024:
            break
        attr_types.append(hex(attr_type))
        if attr_type == 0xFFFFFFFF:
            break
        offset += attr_len
    return {
        "signature": signature,
        "usa_offset": usa_off,
        "usa_count": usa_cnt,
        "sequence": sequence,
        "links": links,
        "flags": hex(flags),
        "used": used,
        "attributes": attr_types,
    }

for name in ("record_16.bin", "record_19.bin"):
    print(name, parse(BASE / name))
```

The function reads a 1024-byte record and unpacks header fields. It then walks the attribute chain and collects type codes. Interpretation: type `0x10` is `$STANDARD_INFORMATION`, `0x30` is `$FILE_NAME`, and `0x80` is `$DATA`. A flags value with bit 0 clear means the record is not in use. Error handling stops on an invalid length.

## Expected Output

The following values are illustrative and were not captured from a real run.

`fls` output includes a line like `* 19: /docs/gone.txt`. The asterisk marks a deleted entry.

The Python parser prints dictionaries similar to the following text.

```text
record_16.bin signature b'FILE' sequence 1 flags 0x1 used 392 attributes ['0x10', '0x30', '0x80', '0xffffffff']
record_19.bin signature b'FILE' sequence 1 flags 0x0 used 376 attributes ['0x10', '0x30', '0x80', '0xffffffff']
```

The important difference is the flags value. `0x1` means in use. `0x0` means not in use. Both records keep their attributes.

`istat` output for record 19 shows four `$STANDARD_INFORMATION` times and four `$FILE_NAME` times. The values are raw tool output and must not be assumed correct in absolute time.

## Technical Explanation

An MFT record is a fixed-size container. The header carries a signature, fixup array offsets, a sequence number, flags, and attribute offsets. The in-use flag is bit 0 of the flags field. Deletion clears this bit. The attribute chain follows after the first attribute offset. Each attribute has a type code and length.

`$STANDARD_INFORMATION` holds four timestamps. `$FILE_NAME` holds four more. The two sets change under different operations. A move between directories can change `$FILE_NAME` times without changing `$STANDARD_INFORMATION`. This is why the record has eight timestamps.

The fixup array protects each 512-byte sector inside the 1024-byte record. A parser checks that sector tails match the fixup value before restoring original bytes. A valid signature and valid fixups support the conclusion that the bytes are a real record.

### Extended Procedure Notes

Choosing record numbers is the first source of error. `fls` prints the record number before each path. Use that number with `icat` and `istat`. If you guess a number, you may read a system record or an extension record. A system record such as record 6 describes `$Bitmap`, not a user file. An extension record has a nonzero base reference and often no `$FILE_NAME` attribute. Always check the record header before interpreting the output.

The in-use flag is a single bit. It is easy to misread when flags are printed as a decimal number. Convert the value to hexadecimal first. A value of `0x1` means in use and not a directory. A value of `0x3` means in use and a directory. A value of `0x2` means not in use but still a directory. A value of `0x0` means not in use and not a directory. Record all four cases in your notes when you see them.

The sequence number is not a delete counter. It increments when a slot is reused. A record with sequence number 5 may have been reused four times, but some code paths increment it for other reasons. Report it as a reuse indicator, not as an exact count of deletions.

A record may contain two `$FILE_NAME` attributes. One uses the Win32 namespace and one uses the DOS short-name namespace. Your parser should print both. If your parser prints only one, note that limitation. The name shown by a graphical tool is usually the Win32 name. The short name can preserve clues from an older creation event.

When `istat` and your Python parser disagree, check three things. First, check that both read the same record number from the same image. Second, check that your parser applies fixups before reading attribute values. Third, check that your parser stops at the used size. A parser that reads beyond the used size can report slack as attributes. A parser that ignores fixups can read wrong name bytes.

### Recording the Result

Write a table with one row per extracted record. Columns should include record number, signature, sequence number, flags, used size, attribute types, name, tool cross-check, and confidence. Confidence should be high when signature, fixups, and tool output agree. Confidence should be medium when one check fails. Confidence should be low when only slack bytes support a name.

Record the command line used for each extraction. A reviewer should be able to repeat your work. Include the image path, record number, output path, and tool version. Do not write the recovered records into the original directory.

## Evidence Interpretation

Use a structured table in your notes.

| Statement | Category | Basis |
|---|---|---|
| Record 19 flags value is 0x0 | Observation | Python parser output |
| Record 19 was not allocated at acquisition | Interpretation | In-use bit is clear |
| The file was deleted by a person | Assumption | Not supported by metadata alone |
| Both records contain type 0x10 and 0x30 | Observation | Attribute chain walk |
| The two timestamp sets may differ | Interpretation | Different update rules |
| The file creation time is known exactly | Assumption | Clock accuracy not verified |

Do not report a timestamp as proof of human action. Report the raw value, the source attribute, and the timezone assumption.

## Alternative Explanations

A record with a clear in-use flag can result from the `rm` command in setup, a failed create, or a move that released the slot. A record with sequence number 1 has probably not been reused, but a high sequence number does not prove deliberate reuse. A missing attribute can result from extension records rather than deletion. A difference between `istat` and your parser can come from a version difference or from fixups that your parser did not apply.

If the extracted record does not start with `FILE`, check the record number and confirm that `icat` used the same image.

### Reporting Checklist

Before writing the finding, collect these items in one place. The case identifier and evidence identifier must appear in the report. The evidence description must name the image file and its hash. The tool list must include versions. The command log must show every command that read the image. The timezone of the analysis system must be recorded. The validation results must be listed with pass or fail for each check.

For each record you analyzed, record the record number, the extraction command, the output file name, and the output hash. A reviewer should be able to repeat the extraction from the command log and compare hashes. If you used a Python script, keep the script in the output directory and record its version or checksum.

The interpretation section must use the three categories consistently. Observation means a value you read from the working copy. Interpretation means a conclusion drawn from that value using a documented rule. Assumption means something you cannot prove from the evidence. A statement that the file was deleted is an interpretation based on the in-use flag. A statement that a person deleted it is an assumption.

The limitations section must mention that the image is synthetic and small. It must mention that real volumes may contain extension records, fragmented records, and reused slots. It must mention that solid-state drives may discard deleted records quickly. It must mention that all shown output in this lab guide is illustrative and was not captured from a real run.

## Validation Procedure

1. Confirm that original and working hashes match.
2. Confirm that `fls` reports the same record numbers used in extraction.
3. Confirm that both extracted records begin with `FILE`.
4. Confirm that fixup offsets are inside the record and that sector tails match.
5. Confirm that `istat` and your parser agree on flags and attribute types.
6. Confirm that the deleted record has bit 0 clear in the flags field.
7. Record each validation result with tool versions.

A matching hash supports integrity. It does not prove authenticity.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses small files with resident data. It does not show data runs, extension records, or fragmented MFTs. Real volumes may have records that were reused many times. Solid-state drives may discard deleted records quickly. Live acquisition changes metadata. All code output shown here is labelled `NOT_TESTED` and is illustrative.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Confirm no loop device remains attached.
2. Keep the original image and hash manifest.
3. Archive scripts and derived records under the output directory.
4. Remove empty mount points.
5. Record the end time of the lab.
6. Do not modify case records.

## Review Questions

1. Which header field shows that a record is not in use?
2. Why do MFT files have eight timestamps?
3. What does a fixup array validate?
4. What is the difference between an attribute type code and an attribute instance?
5. Why should you cross-check a parser with a second tool?
6. What alternative explanations exist for a clear in-use flag?
7. Why is a sequence number not proof of deliberate anti-forensics?

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
