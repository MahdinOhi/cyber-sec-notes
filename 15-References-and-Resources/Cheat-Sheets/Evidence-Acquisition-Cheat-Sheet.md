---
title: Evidence Acquisition Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - forensics
  - evidence-acquisition
  - cheat-sheet
  - chain-of-custody
url: https://csrc.nist.gov/pubs/sp/800/86/final
related_modules:
  - 09-Digital-Forensics/Evidence-Collection
  - 09-Digital-Forensics/Chain-of-Custody
  - 09-Digital-Forensics/Forensics-Tools
---

# Evidence Acquisition Cheat Sheet

> [!info]+ Key idea
>
> Evidence acquisition is the process of capturing data in a way that preserves its integrity and documents who handled it. Collect the most volatile data first, work on a verified copy, and record every step with hashes and timestamps.

> [!warning]+ Scope of this note
>
> All commands are illustrative. They were not executed in this environment. Use them only in an authorized lab or an incident that you are formally assigned. Never collect data from systems you do not own or have written permission to examine.

---

## Topic and Purpose

This cheat sheet covers the practical side of digital evidence acquisition. Acquisition means making a defensible copy of data from a computer, storage device, or network. It does not mean analyzing the data. Analysis changes file access times and is performed later on a working copy.

The purpose is to give a repeatable sequence of steps. A good acquisition answers four questions later: what was collected, when it was collected, who collected it, and how do we know it was not altered. NIST SP 800-86 describes forensics from an information technology view and lists files, operating systems, network traffic, and applications as data sources. RFC 3227 provides the order of volatility and the chain-of-custody guidance used below.

Two rules dominate everything else. First, collect before you analyze. Second, minimize changes to the original data. Even reading a file can update its access time on some systems, so plan the command order in advance.

The primary note set for this subject sits at `09-Digital-Forensics/Evidence-Collection/`. Chain-of-custody templates sit at `09-Digital-Forensics/Chain-of-Custody/`. The tools themselves are covered in `09-Digital-Forensics/Forensics-Tools/`.

---

## Prerequisites

Before touching evidence, confirm each item below.

- Written authorization that names the systems, the data scope, and the analyst.
- A written evidence collection procedure from your organization. RFC 3227 says each site should build its own procedure and validate it in advance.
- A clean collection workstation with trusted, statically linked tools on read-only media.
- Write blockers or a boot environment that does not mount the evidence read-write.
- Target media with more capacity than the source, labeled before use.
- A time source and a documented clock offset. Record whether each timestamp is UTC or local time.
- A transcript method. The `script` utility on Unix creates a session log, but the log must never be written to the evidence media.
- A hash utility and a place to store the hash values separately from the evidence.

Basic knowledge of disks, file systems, and the Linux shell is assumed. You should understand what a block device is and what mounting a file system means before using the commands here.

---

## Order of Volatility

RFC 3227 orders collection from the most fragile data to the most stable data. Use this list as a default and adjust it for your platform.

| Order | Data source | Typical collection method |
|---:|---|---|
| 1 | CPU registers and cache | Specialized acquisition tools, rarely available on a live system |
| 2 | Routing table, ARP cache, process table, kernel statistics, memory | `ip`, `ss`, `ps`, memory acquisition tool |
| 3 | Temporary file systems | File copy from a controlled mount |
| 4 | Disk storage | Bit-level image with a write blocker |
| 5 | Remote logging and monitoring data | Export from the log server |
| 6 | Physical configuration and network topology | Configuration export and diagrams |
| 7 | Archival media | Bit-level image of backup media |

The logic is simple. Data that disappears on power loss must be collected before data that survives a reboot. Memory holds encryption keys and process evidence that a disk image will never contain. A full disk image does not replace a memory image.

```mermaid
flowchart TD
  A["Confirm authorization and scope"] --> B["Document time and clock drift"]
  B --> C["Collect volatile data"]
  C --> D["Acquire memory image"]
  D --> E["Acquire disk image with write blocker"]
  E --> F["Hash every acquisition"]
  F --> G["Record chain of custody"]
  G --> H["Analyze a verified working copy"]
```

The diagram shows a one-way sequence. Each step produces an artifact that the next step depends on. Analysis is deliberately last. Skipping the hash step breaks the link between the original and the copy.

---

## Commands and Syntax

### Time and identity capture

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
date +"%Z %z"
uname -a
hostname
```

The first command prints the current UTC time in a stable format. The second records the local time zone and its offset from UTC. `uname -a` records the kernel name and version. `hostname` records the system name. Put all four outputs at the start of your notes.

### Live system state on Linux

```bash
ip addr show
ip route show
ip neigh show
ps auxww
ss -tunap
lsof -nP
```

Each command reports one class of volatile data. `ip addr show` lists interfaces and addresses. `ip route show` lists the routing table. `ip neigh show` lists the neighbor cache, which is the IPv4 equivalent of an ARP cache. `ps auxww` lists processes with full command lines. `ss -tunap` lists TCP and UDP sockets with the owning process. `lsof -nP` lists open files without resolving names or ports, which is faster and avoids network lookups.

### Disk acquisition with dd

```bash
sudo dd if=/dev/sdb of=/mnt/evidence/lab-disk-01.dd bs=4M status=progress conv=sync,noerror
sha256sum /mnt/evidence/lab-disk-01.dd > /mnt/evidence/lab-disk-01.dd.sha256
```

`if` names the input device. `of` names the output file. `bs=4M` sets the block size, which balances speed and error recovery. `status=progress` prints transfer progress. `conv=sync,noerror` asks the tool to continue after read errors and pad the affected block with zeros. That padding preserves alignment but changes the content of unreadable sectors, so record any read errors in your notes.

> [!important]+ Verify the device name
>
> A wrong `if` value can overwrite the wrong source or copy the wrong disk. Confirm the device with `lsblk` and size information before starting. Never guess a device path.

### Disk acquisition with ewf-tools

```bash
ewfacquire -t lab-disk-01 -f /mnt/evidence -d /dev/sdb -u -b 4M -c sha256
```

The Expert Witness Format stores metadata and hashes inside the evidence file. `-t` sets the evidence name. `-f` sets the output folder. `-d` sets the source device. `-u` writes an evidence file instead of a raw image. `-b` sets the sector block size. `-c` selects the hash algorithm. Check the installed version because flag names change between releases.

### Image verification with The Sleuth Kit

```bash
mmls /mnt/evidence/lab-disk-01.dd
fls -r -p -o 2048 /mnt/evidence/lab-disk-01.dd
```

`mmls` prints the partition layout and sector offsets. `fls` lists file names and inode numbers. The `-o` value is the partition offset in sectors, taken from the `mmls` output. Use these tools against a working copy, not the only evidence copy.

### Windows live state

```powershell
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion
Get-Process | Select-Object Id, ProcessName, Path
Get-NetTCPConnection -State Established
```

These cmdlets read identity, processes, and active connections. They are read-only in the form shown. Run them from a trusted PowerShell session and capture the output to a transcript stored away from the evidence.

---

## Parameters Worth Memorizing

| Parameter | Tool | Meaning | Practical note |
|---|---|---|---|
| `if=` | `dd` | Input file or device | Double-check before use |
| `of=` | `dd` | Output file | Must not be on the source device |
| `bs=` | `dd` | Block size | Larger values are faster, smaller values isolate errors |
| `conv=noerror,sync` | `dd` | Continue after errors and pad | Record every reported error |
| `status=progress` | `dd` | Show progress | Available in modern coreutils |
| `-o` | `fls` | Partition offset in sectors | Read it from `mmls` |
| `-u` | `ewfacquire` | Use evidence file format | Stores metadata and hash |
| `-c` | `ewfacquire` | Hash algorithm | Prefer SHA-256 |

---

## Practical Examples

Example one: a lab virtual machine with a second virtual disk attached as `/dev/sdb`. The analyst records the time, confirms the device with `lsblk`, images it with `dd`, and hashes the image. The resulting files are `lab-disk-01.dd` and `lab-disk-01.dd.sha256`. Both stay on a separate analysis workstation.

Example two: a Windows lab host with a suspicious process. The analyst captures `Get-Process` and `Get-NetTCPConnection` output to a transcript, acquires memory with a documented tool, then powers down before imaging the disk. The order follows the volatility table.

Example three: a disk with a suspected bad sector. `dd` reports one read error. The analyst records the sector number, keeps the padded image, and repeats the acquisition with a smaller block size if the tool supports it. The report states that one sector could not be read and was zero-filled. Transparency matters more than a perfect image.

---

## Output Format

A good acquisition produces three artifacts.

First, a raw or evidence-format image file. A raw image is a byte-for-byte copy. An evidence file adds metadata such as case number, examiner, and internal hash.

Second, a hash file. The standard `sha256sum` line has the digest, two spaces, and the file name.

```text
3f786850e387550fdab836ed7e6dc881de23001b8e4d4f0f0a1b2c3d4e5f6070  lab-disk-01.dd
```

The value above is illustrative and is not a real digest. Never invent or copy a hash. Generate it from the actual evidence.

Third, an acquisition log. Record these fields for each item:

- Evidence item number and description.
- Source device or system name.
- Date and time in UTC, plus the local time zone.
- Tool name and version.
- Command line used.
- Hash algorithm and hash value.
- Name and signature of the person who collected it.
- Custody transfers with date, time, and recipient.

---

## Common Errors

- Mounting the evidence file system read-write before imaging it. This changes metadata and can add files.
- Imaging the wrong device because the device name changed after a reboot.
- Storing the image on the same physical disk as the source.
- Forgetting to record the time zone. A timestamp without a zone is ambiguous.
- Trusting binaries on the suspect system. A rootkit can hide processes and files.
- Shutting down before capturing memory. This destroys the most volatile evidence.
- Using `conv=noerror` without documenting the errors it hid.
- Hashing before the copy finishes, which produces a digest of an incomplete file.
- Calling an acquisition complete when only selected files were copied. A file copy is not a bit-level image.

---

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Hash values differ between two reads | Source changed during acquisition or hardware error | Re-acquire with a write blocker and record the difference |
| `dd` reports input/output error | Bad sector or failing media | Record the sector and decide whether to continue with padded output |
| Image is much smaller than expected | Wrong `if` value or a sparse source | Stop, confirm device size with `lsblk`, and restart |
| `mmls` shows no partitions | Wrong offset, damaged partition table, or non-disk image | Try `file` on the image and check the acquisition log |
| Process list looks empty | Untrusted or replaced system utility | Use trusted media and compare with a second tool |
| Clock times do not line up across systems | Unsynchronized clocks and unrecorded drift | Record drift and avoid claiming exact event ordering |

When a step fails, document the failure itself. A failed attempt with a clear explanation is better than a silent gap in the record.

---

## Security Considerations

- Work only within written authorization. Scope creep is a legal and ethical problem.
- Respect privacy rules. RFC 3227 warns against collecting personal data without strong justification.
- Use a write blocker whenever possible. It prevents accidental writes to the source.
- Keep originals readonly and analyze only a verified working copy.
- Store evidence media in a controlled location. Restrict and log access.
- Treat evidence as potentially malicious. Malware on a disk image can infect a careless analysis workstation.
- Never alter evidence to make a report look cleaner. If a step failed, say so.
- A matching hash supports integrity. It does not prove authenticity. State that distinction in reports.

---

## Related Notes

- [[Timeline-Analysis-Cheat-Sheet]] for event ordering after acquisition.
- [[Disk-Analysis-Cheat-Sheet]] for examination of a verified working copy.
- [[Memory-Analysis-Cheat-Sheet]] for handling a memory image.
- [[Python-File-Hashing-Tool]] for scripted hashing of many files.
- Path text: `09-Digital-Forensics/Evidence-Collection/`, `09-Digital-Forensics/Chain-of-Custody/`.

---

## References

- NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response, August 2006. https://csrc.nist.gov/pubs/sp/800/86/final — Accessed 2026-11-27.
- RFC 3227, Guidelines for Evidence Collection and Archiving, February 2002. https://datatracker.ietf.org/doc/html/rfc3227 — Accessed 2026-11-27.
- The Sleuth Kit and Autopsy, official project site. https://www.sleuthkit.org/ — Accessed 2026-11-27.
- libewf and ewf-tools project documentation. https://github.com/libyal/libewf — status REVIEW_REQUIRED, not fetched during this pass.
- GNU Coreutils manual, `dd` invocation. https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html — status REVIEW_REQUIRED, not fetched during this pass.
