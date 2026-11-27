---
title: Disk Analysis Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - forensics
  - disk-analysis
  - cheat-sheet
  - sleuthkit
url: https://www.sleuthkit.org/sleuthkit/
related_modules:
  - 09-Digital-Forensics/Disk-Forensics
  - 09-Digital-Forensics/File-System-Analysis
  - 09-Digital-Forensics/Forensics-Tools
---

# Disk Analysis Cheat Sheet

> [!info]+ Key idea
>
> Disk analysis examines partitions, file systems, files, and unallocated space on a verified working copy. Start with the partition layout, then the file system, then individual files. Record each offset you use.

> [!warning]+ Scope of this note
>
> Commands are illustrative and were not executed in this environment. Work only on a copy of an authorized lab image. Mounting evidence read-write destroys its forensic value.

---

## Topic and Purpose

Disk analysis is the examination of storage media after acquisition. It answers questions about what files existed, when they changed, what was deleted, and what remains in unallocated space. This note focuses on the command-level workflow using The Sleuth Kit and read-only mounts.

The purpose is to give a safe order of operations. Begin with the partition table, identify the file system type, list files and directories, inspect specific files, then examine slack and unallocated space. Each step narrows the scope.

Deeper theory belongs in `09-Digital-Forensics/Disk-Forensics/` and `09-Digital-Forensics/File-System-Analysis/`. Tool background belongs in `09-Digital-Forensics/Forensics-Tools/`. This cheat sheet does not repeat that theory.

---

## Prerequisites

- A verified working copy of a disk image and its hash record.
- The Sleuth Kit installed in a lab, plus `file`, `lsblk`, and a hash utility.
- Knowledge of sector size. Most modern disks report 512 byte logical sectors, but some use 4096 byte sectors.
- The partition offset in sectors. You get it from `mmls`, not from a guess.
- A clean analysis directory with enough free space for extracted files.
- Authorization that covers examination of the data on the image.

Sector arithmetic matters. If a partition starts at sector 2048 and each sector is 512 bytes, the byte offset is 2048 multiplied by 512, which equals 1,048,576. The `-o` option in Sleuth Kit tools uses sectors. The `offset` option in `mount` uses bytes. Confusing the two is a common error.

---

## Workflow

```mermaid
flowchart TD
  A["Verify image hash"] --> B["Identify partition layout with mmls"]
  B --> C["Read file system details with fsstat"]
  C --> D["List files with fls"]
  D --> E["Extract a file with icat"]
  E --> F["Inspect metadata with istat"]
  F --> G["Examine unallocated space with blkls"]
```

The diagram shows a narrowing investigation. Each tool answers one question. Do not jump to file extraction before you know the partition offset.

---

## Commands and Syntax

### Verify and classify the image

```bash
sha256sum -c /mnt/work/lab-disk-01.dd.sha256
file /mnt/work/lab-disk-01.dd
```

The first command checks the stored hash against the working copy. The second reports whether the file looks like a DOS/MBR image, a GUID partition table image, or another format.

### Partition layout

```bash
mmls /mnt/work/lab-disk-01.dd
```

`mmls` prints a table of partitions with a slot number, start sector, end sector, and description. The start sector of the partition you need becomes the `-o` value in later commands. An offset of 2048 is common for GPT and modern MBR layouts.

### File system details

```bash
fsstat -o 2048 /mnt/work/lab-disk-01.dd
```

`fsstat` reports the file system type, block size, block counts, and time zone hints. On NTFS it also reports the volume serial number and last mounted state. Read this output before listing files.

### List files and directories

```bash
fls -r -p -o 2048 /mnt/work/lab-disk-01.dd
fls -r -p -d -o 2048 /mnt/work/lab-disk-01.dd
```

The first command lists all allocated files and directories recursively with full paths. The second adds deleted entries with `-d`. Deleted entries may still have valid metadata, but their content may be partly overwritten.

### Extract a file

```bash
icat -o 2048 /mnt/work/lab-disk-01.dd 128 > /mnt/work/extracted/report.txt
sha256sum /mnt/work/extracted/report.txt
```

`icat` writes the content of an inode to standard output. The number 128 is an illustrative inode from `fls` output. Redirect the output to a new file in your analysis directory and hash it immediately.

### Inspect metadata

```bash
istat -o 2048 /mnt/work/lab-disk-01.dd 128
```

`istat` prints metadata for one inode. It shows timestamps, size, owner, group, and the data runs that locate content. Use it to check whether a deleted entry still points to intact blocks.

### Examine unallocated space

```bash
blkls -o 2048 /mnt/work/lab-disk-01.dd > /mnt/work/unallocated.bin
```

`blkls` writes unallocated blocks to a file. Text searches against this file can find fragments of deleted documents. Treat every hit as a lead, not as proof of a complete file.

### Read-only mount

```bash
sudo mount -o ro,norecover,loop,offset=1048576 /mnt/work/lab-disk-01.dd /mnt/work/mnt
```

The `ro` option prevents writes. `norecover` avoids automatic file system repair on mount. `loop` maps the image to a block device. `offset` is in bytes and here equals sector 2048 multiplied by 512. Unmount with `sudo umount /mnt/work/mnt` when finished.

---

## Parameters Worth Memorizing

| Parameter | Tool | Meaning | Practical note |
|---|---|---|---|
| `-o` | Sleuth Kit tools | Partition offset in sectors | Get it from `mmls` |
| `-r` | `fls` | Recursive listing | Includes subdirectories |
| `-p` | `fls` | Full path display | Easier to read than inode only |
| `-d` | `fls` | Include deleted entries | Deleted does not mean recoverable |
| `offset=` | `mount` | Byte offset for loop mount | Sectors multiplied by sector size |
| `ro,norecover` | `mount` | Read-only, no repair | Protects the working copy |

---

## Output Format

`mmls` output is a table similar to this illustrative example.

```text
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

      Slot      Start        End          Length       Description
00:  Meta      0000000000   0000000000   0000000001   Primary Table (#0)
01:  -----     0000000000   0000002047   0000002048   Unallocated
02:  00:00     0000002048   0002097151   0002095104   Linux (0x83)
```

`fls` output uses a type letter, inode number, and path. A line ending in `(deleted)` marks an unallocated directory entry. `istat` output is a labeled block of fields. `icat` output is raw file content, so route it to a file and hash it.

For every extracted file, record the inode, the source image, the offset, the tool version, and the resulting hash. This makes the extraction repeatable.

---

## Common Errors

- Using a sector offset where a byte offset is required, or the reverse.
- Mounting a working copy read-write, which changes access times and can create journals.
- Assuming deleted means erased. Deleted entries can survive with intact content, or be gone.
- Treating a text string in unallocated space as a complete file.
- Extracting files into the evidence directory instead of a separate analysis directory.
- Skipping hash verification before analysis begins.
- Ignoring file system type. NTFS, ext4, and FAT have different metadata and timestamp rules.

---

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| `mmls` reports an unknown layout | Damaged partition table or non-disk image | Check `file` output and compare with acquisition notes |
| `fsstat` cannot detect a file system | Wrong offset or unsupported file system | Recheck sector arithmetic and tool support |
| `fls` shows no files | Wrong offset or encrypted volume | Verify offset and look for encryption markers |
| `icat` produces empty output | Deleted file with overwritten runs | Report as unrecoverable, do not invent content |
| Loop mount fails with permission error | Missing loop device access or wrong offset | Use Sleuth Kit tools instead of mounting |
| Extracted file will not open | Partial recovery or wrong inode | Re-extract and compare the hash with any known value |

If a tool fails, write the exact command and error into the case notes. Another analyst must be able to see what you tried.

---

## Security Considerations

- Use a working copy and verify its hash before and after analysis.
- Use a write blocker during acquisition, as described in [[Evidence-Acquisition-Cheat-Sheet]].
- Malware on an image can execute if you open extracted files on a host. Keep analysis in an isolated lab.
- Disk images may contain personal data. Restrict access and store results securely.
- Never modify metadata to improve a report. Report what you observed.
- A recovered file is not automatically authentic. Correlate with timeline and log evidence.
- Encrypted volumes limit analysis. Record the limitation instead of guessing at content.

---

## Worked Example

A lab image contains a file named `notes.txt` that the exercise asks you to recover. The analyst starts by verifying the working copy hash. `mmls` reports a Linux partition starting at sector 2048. `fsstat -o 2048` confirms an ext4 file system. All later commands use that same offset.

`fls -r -p -o 2048` lists a directory entry for `/home/lab-user/notes.txt` with inode 128 and a `(deleted)` marker. The analyst records the inode and checks `istat -o 2048 image 128`. The metadata shows a size of 412 bytes and a modify time of 2026-11-01T09:14:07Z. The data runs point to blocks that have not been reallocated.

`icat -o 2048 image 128` extracts the content into the analysis directory. The analyst hashes the extracted file immediately. A text editor opens the copy and shows a short note. The report states that a deleted directory entry was found, that the content was recoverable, and that the metadata timestamps were observed values. It does not state who deleted the file or why.

The analyst then runs `blkls` and searches the unallocated output for a keyword from the note. A second hit appears. That hit is reported as a fragment in unallocated space, not as a second complete file. Without a valid inode and size, the analyst cannot prove the fragment belongs to a separate document.

Finally, the analyst compares the extraction with a timeline built in [[Timeline-Analysis-Cheat-Sheet]]. The modify time lines up with an editor process in a memory image. The report labels the association as supporting context rather than proof.

This example shows why the order of operations matters. Partition layout first, metadata second, content third, unallocated space last.

---

## Documentation Checklist

Record these items for every disk examination.

- The image file name and its verified hash.
- The hash of the working copy if it differs from the original.
- The partition table type and the offset used in sectors.
- The file system type and relevant geometry from `fsstat`.
- The exact command line for each tool, including inode numbers and offsets.
- Tool versions and the platform they ran on.
- Every extracted file name with its inode and hash.
- Whether an entry was allocated or deleted.
- Any error message returned by a tool.
- The analyst name and the UTC time of each step.

A reviewer should be able to repeat the examination from this record alone. If a step cannot be repeated, write why.

---

## Common Questions

Can a deleted file always be recovered? No. Recovery depends on whether the directory entry survives and whether the data blocks were reused. A deleted entry with intact runs is the best case. A fragment in unallocated space is the weakest case.

Why not open the image directly in a file manager? A file manager can write metadata, create thumbnails, and update access times. Use tools that read the image as data. If you must mount it, use the read-only options shown above.

Does a matching hash prove the image is authentic? No. It proves the copy still matches the value recorded at acquisition. Authenticity rests on the collection process and the chain of custody.

---

## Related Notes

- [[Evidence-Acquisition-Cheat-Sheet]] for image creation and hashing.
- [[Timeline-Analysis-Cheat-Sheet]] for file timestamp ordering.
- [[Memory-Analysis-Cheat-Sheet]] for volatile evidence that disk analysis cannot recover.
- [[Python-File-Hashing-Tool]] for hashing batches of extracted files.
- Path text: `09-Digital-Forensics/Disk-Forensics/`, `09-Digital-Forensics/File-System-Analysis/`.

---

## References

- The Sleuth Kit, official project site and tool documentation. https://www.sleuthkit.org/sleuthkit/ — Accessed 2026-11-27.
- Autopsy digital forensics platform. https://www.autopsy.com/ — status REVIEW_REQUIRED, not fetched during this pass.
- NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response. https://csrc.nist.gov/pubs/sp/800/86/final — Accessed 2026-11-27.
- libyal documentation for evidence formats. https://github.com/libyal — status REVIEW_REQUIRED, not fetched during this pass.
- RFC 3227, Guidelines for Evidence Collection and Archiving. https://datatracker.ietf.org/doc/html/rfc3227 — Accessed 2026-11-27.
