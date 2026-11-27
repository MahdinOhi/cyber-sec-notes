---
title: Swap Space
aliases:
  - Linux Swap
  - Windows Pagefile and Hibernation
  - Paging File Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - memory
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory-Related Storage
difficulty: intermediate
---

# Swap Space

> [!info]+ Key idea
>
> Swap space is disk storage that holds memory pages pushed out of RAM. Linux uses swap partitions and swap files; Windows uses pagefile.sys and hiberfil.sys. These files can preserve fragments of process memory long after a program closes, but they are incomplete, easily overwritten, and never prove by themselves who acted.

> [!warning]+ Evidence integrity rule
>
> Acquire the volume that holds swap as a forensic image, or acquire the swap file through a read-only path. Searching a live pagefile changes it. Work on a verified copy and record its hash. See [[Volatile-vs-Non-Volatile-Evidence]] and [[Memory-Acquisition]] for the surrounding acquisition rules.

---

## 1. Fundamentals: why memory goes to disk

A computer has more virtual address space than physical RAM. The operating system gives each process the illusion of a large private memory space. When RAM fills, the operating system moves least-recently-used pages to disk. This is called paging or swapping. The disk area that holds those pages is swap space.

The move is transparent to the program. The program reads a memory address, the hardware reports a page fault, and the operating system loads the page back from disk. The program cannot tell that the page was ever on disk. From a forensic view, this transparency is valuable. Data that existed only in RAM can appear on disk without the program's knowledge.

Two broad behaviours matter. A page that is modified while in RAM is called dirty. A dirty page must be written to disk before its physical frame can be reused. Clean pages backed by a file may simply be discarded and re-read later. Swap focuses on anonymous pages, which are pages not backed by a named file, such as a process heap or stack.

### 1.1 Linux terminology

Linux calls the area a swap area. It can be a dedicated partition or a regular file inside a filesystem. The tools `mkswap` prepares an area, `swapon` enables it, and `swapoff` disables it. The file `/proc/swaps` lists active areas. The kernel sysctl `vm.swappiness` controls the relative willingness to swap, and `vm.page-cluster` controls how many consecutive pages are read from swap in one operation. These tuning values are documented in the Linux kernel administration guide.

### 1.2 Windows terminology

Windows calls the area a paging file. The usual file name is `pagefile.sys` at the root of a volume. Windows can manage the size automatically or use a configured range. The registry value `PagingFiles` under the memory management key lists configured paging files. `ExistingPageFiles` lists the files actually in use. The value `ClearPageFileAtShutdown` requests clearing at shutdown, but an examiner must not assume it succeeded after a crash or power loss.

Windows also writes `hiberfil.sys` when the machine hibernates. Hibernation saves the contents of physical memory to disk and powers the system down. Fast Startup also uses a reduced hibernation file even when full hibernation is disabled. Crash dumps, often named `MEMORY.DMP`, record memory at the time of a stop error. All three files can contain memory content, but they differ in trigger and scope.

### 1.3 A simple example

A user opens an encrypted messaging application. The application decrypts a message into RAM to display it. Later the operating system moves that memory page into the pagefile. The application closes. The message is no longer visible in the application database, but a fragment may remain in the pagefile. An examiner searching the pagefile image may find a readable string. That is an observation. The interpretation that the user read the message at a particular time is not supported without timestamps and other artefacts.

### 1.4 Terminology

| Term | Meaning |
|---|---|
| Page | A fixed-size block of memory managed by the operating system |
| Page fault | An event raised when a required page is not in RAM |
| Anonymous page | A memory page not backed by a named file |
| Dirty page | A modified page that must be written before reuse |
| Swap area | Linux disk area used for paging |
| Paging file | Windows disk file used for paging, usually pagefile.sys |
| Hibernation file | Windows file holding saved physical memory, hiberfil.sys |
| Crash dump | File holding memory captured at a system crash |
| Swap cache | Kernel structure that tracks pages currently in swap |

---

## 2. Technical internals: structure and behaviour

### 2.1 Linux swap area layout

A Linux swap area begins with a header in the first page. The header records information such as the page size and the number of usable pages. A signature appears near the end of that first page. Modern Linux swap areas commonly carry the signature `SWAPSPACE2`; older areas used `SWAP-SPACE`. The exact signature and header layout depend on the kernel version and page size, so a tool should identify the version rather than assume one layout. The rest of the area is organised into page-sized slots. A slot may hold one swapped-out page.

When a page is written to swap, the kernel records a slot number and a swap type in the page table entry of the process. When the page is needed again, the kernel uses that entry to find the slot. When the page is freed, the slot is marked available but its old bytes are not necessarily erased. Those stale bytes are the forensic target.

A swap file inside a filesystem has an extra layer. The kernel uses the file's block map to locate slots. A swap file can be fragmented across the host filesystem, so carving a raw swap file from an image may need care. A dedicated swap partition has no filesystem layer and is simpler to interpret.

Encrypted swap is common. Linux may place swap on a dm-crypt or LUKS device. The on-disk bytes are then ciphertext and string searches fail. Compressed RAM devices such as zram hold swapped pages in RAM instead of on disk. zswap compresses pages before writing them to a disk-backed swap device. Both reduce the amount of readable data on disk.

### 2.2 Windows paging file layout

`pagefile.sys` is a system file at the root of a volume. Windows stores it as a sequence of pages or clusters. A paging file can grow and shrink when the size is system managed. It is opened exclusively by the kernel while the system runs, which is why live copying is unreliable. The registry keys under `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management` control configuration. An examiner should capture those values as part of the case record because they explain why a paging file has a certain size and location.

Windows may place multiple paging files on multiple volumes. Each is recorded in configuration. A paging file on a volume with BitLocker is encrypted at rest by the volume encryption, not by a paging-specific key. If the volume is unlocked and imaged logically, the pagefile appears decrypted. A raw image of the locked volume does not.

### 2.3 Hibernation and crash dumps

`hiberfil.sys` stores a compressed image of physical memory plus metadata that describes memory ranges. The file begins with a header. Windows can use full, reduced, or no hibernation, a setting commonly changed with `powercfg /h /type`. Fast Startup writes a reduced hibernation file containing kernel state so the next boot can skip part of initialisation. An examiner must not assume that a small hiberfil.sys contains nothing useful.

A crash dump is written when Windows stops with a bug check. Depending on configuration, it may contain a full memory image, a kernel-only image, or a small dump with limited data. The file name is typically `MEMORY.DMP` in the Windows directory, and smaller dumps may be in `%SystemRoot%\Minidump`. Crash dumps are created by a failure event, so they capture a specific moment.

### 2.4 Where swap content comes from

The diagram shows the path from a process page to a forensic copy. The same path applies in principle to Linux and Windows, although the file names and headers differ.

```mermaid
flowchart TD
  A["Process uses memory page"] --> B["Operating system marks page dirty"]
  B --> C["Memory pressure triggers paging"]
  C --> D["Page written to swap or paging file"]
  D --> E["Original page freed in RAM"]
  E --> F["Stale bytes remain on disk"]
  F --> G["Image the volume read-only"]
  G --> H["Search extracted swap copy"]
```

The key stage is the write. After the write, the page may be overwritten later by a different process. The pagefile is a shared pool, so data from many processes can sit in nearby slots. There is no reliable link between a page and its former owner after the page table entry is removed.

### 2.5 Acquisition mechanisms

There are three practical ways to obtain swap content.

1. Image the whole volume that contains the swap file. This preserves the file, surrounding filesystem metadata, and deleted copies of older paging files.
2. Acquire the swap file as a file from a live system through a forensic agent. This is faster but misses unallocated space and older versions.
3. Acquire physical memory while the system runs. This captures pages that have not yet been swapped out and may recover data more completely.

Order matters. Volatile data disappears first, so memory acquisition comes before shutdown. After shutdown, hibernation and crash dumps become available. A pagefile captured after shutdown reflects the last state before the stop, but the shutdown process may have cleared it.

---

## 3. Forensic analysis: value and interpretation

### 3.1 Observation

An examiner images a Windows volume and extracts `pagefile.sys` from the working copy. A string search finds a fragment of a document and a partially visible network address. The file size is 8 GB and its last modification time is recorded. The observed facts are the found strings, the file size, and the recorded metadata. Nothing yet links the strings to a user or a time.

### 3.2 Interpretation

The supported interpretation is that these byte sequences existed in memory at some point before they were written to the paging file. They may come from an application, the operating system, or a kernel driver. A fragment that matches a known document supports that the document's content was in memory. It does not prove the document was opened by a particular person, nor when.

### 3.3 Alternative explanations

- The fragment came from a background service, not the user.
- The same content was present because a preview or indexer read the file.
- The page was written during an earlier session and never overwritten.
- The string is a remnant of a network packet buffered in kernel memory.
- The file was partially cleared at shutdown, so only fragments remain.

### 3.4 Unsupported conclusions

- A pagefile string does not prove user intent or knowledge.
- A timestamp on pagefile.sys usually reflects file management, not the moment a page was written.
- The absence of a string does not prove the data was never in memory; it may have been overwritten or encrypted.
- Ownership cannot be assigned from the pagefile alone because the paging file is shared by all processes and users on the system.

### 3.5 Forensic value

Swap and hibernation files are useful for several questions.

- Recovering command lines, scripts, and text typed into applications.
- Finding fragments of decrypted documents or messages.
- Recovering credentials or keys that were present in memory, subject to legal and policy limits.
- Confirming that a process or payload was active, when combined with process artefacts.
- Extending a timeline with data that never appeared in a normal file.

The value is highest for short-lived data. Passwords, encryption keys, and chat messages may exist in memory for seconds but persist in swap for hours or days.

### 3.6 Privacy and handling

Paging files contain data from every process, including unrelated personal information. Access must be scoped to the authorisation in the case. Search results should be reported in context and not dumped into a broad report. Where policy requires minimisation, record the search terms and the specific hits rather than copying whole files into working papers. Store derived copies under access control and record every transfer.

### 3.7 Reliability and limitations

Reliability of the bytes is high if the image hash verifies. Reliability of interpretation is lower. Pages are written in an order driven by memory pressure, not by event order. A page written early may sit next to a page written much later. Hibernation files may be compressed, so a raw string search can miss content. Encrypted swap defeats searching. Fast Startup changes the hiberfil.sys content without full hibernation. These limits must be stated in any finding.

---

## 4. Practical implementation: read-only inspection

All commands are labelled `NOT_TESTED`. Output shown is illustrative. Run them on working copies in an authorised laboratory. Never run these against original evidence.

### 4.1 Linux: identify active swap

```bash
swapon --show
cat /proc/swaps
free -h
```

Purpose. `swapon --show` lists active swap areas with type, size, used space, and priority. `/proc/swaps` is the kernel's own view. `free -h` shows overall memory and swap use in a readable unit.

Expected output (illustrative). `swapon --show` prints a header with NAME, TYPE, SIZE, USED, and PRIO, followed by rows such as `/dev/sda5 partition 2G 0  -2` and `/swapfile file 1G 128M -3`. The values depend on the system. A missing entry means swap is disabled. Record the kernel version if the layout matters.

Limitation. These commands describe the running system. They do not describe a captured image. Use them to plan acquisition, not as evidence of a past state.

### 4.2 Linux: extract and inspect a swap area from an image

```bash
dd if=derived-raw.img of=swap-copy.img bs=512 skip=2048 count=4194304 status=progress
file swap-copy.img
strings -a -t d swap-copy.img | head -n 40
```

Purpose. `dd` copies a region from a raw disk image to a working file. `skip` and `count` are in 512-byte units and must be calculated from the partition table; the numbers shown are illustrative only. `file` identifies the data by signature. `strings -a` scans the whole file, including binary data, and `-t d` prints decimal offsets.

Expected output (illustrative). `file` may report `Linux swap file` with a version and page size. `strings` prints readable sequences with offsets. Many lines will be fragments without clear meaning.

Errors and risks. A wrong offset produces garbage. `dd` with a wrong `of` path can overwrite evidence; double-check both paths. Do not point `if` at a live device without a write blocker.

### 4.3 Windows: locate paging configuration

Use PowerShell against an offline copy of the registry where possible.

```powershell
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management" /v PagingFiles
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management" /v ClearPageFileAtShutdown
powercfg /h /type
```

Purpose. The first command shows configured paging files. The second shows whether clearing at shutdown is requested. The third reports the hibernation type as full, reduced, or none.

Expected output (illustrative). `PagingFiles` may show `C:\pagefile.sys 0 0`, where zeros mean system managed. `ClearPageFileAtShutdown` may show `0x0`. `powercfg` may print `full`. These values are illustrative and must be read from the actual system.

Limitation. These commands read the running system. On evidence, load the registry hive from the image with an offline registry tool and query the same values. Record the hive path and the tool version.

### 4.4 Searching a pagefile copy with Python

Objective: find printable ASCII and UTF-16LE strings in a pagefile copy and write a small report of offsets.

Dependencies: Python 3.8 or newer, standard library only.

Code labelled `NOT_TESTED`:

```python
import re
from pathlib import Path

pagefile = Path("pagefile-copy.sys")
ascii_pattern = re.compile(rb"[\x20-\x7e]{8,}")
utf16_pattern = re.compile(rb"(?:[\x20-\x7e]\x00){8,}")

hits = []
with pagefile.open("rb") as handle:
    offset = 0
    for block in iter(lambda: handle.read(4 * 1024 * 1024), b""):
        for match in ascii_pattern.finditer(block):
            hits.append((offset + match.start(), "ascii", match.group().decode("ascii", "replace")))
        for match in utf16_pattern.finditer(block):
            text = match.group().decode("utf-16le", "replace")
            hits.append((offset + match.start(), "utf16", text))
        offset += len(block)

for position, encoding, text in hits[:200]:
    print(f"{position}\t{encoding}\t{text[:120]}")
```

Explanation. `re` is the regular expression module. The first pattern finds runs of printable ASCII bytes at least eight characters long. The second finds the same runs encoded as UTF-16LE, which Windows commonly uses. The file is read in 4 MiB blocks so memory use stays low. `offset` tracks the absolute position by adding the block start. The output prints at most 200 hits to keep the report small.

Expected output (illustrative). Each line contains a decimal offset, an encoding label, and up to 120 characters of text. Many hits will be ordinary system strings. The examiner filters them against case terms.

Errors and limits. Byte-spanning matches at block boundaries are missed in this simple version. A production script would overlap blocks by a small margin. Compressed hibernation content will not match. Encrypted data will not match. The script does not attribute a string to a process.

Evidence-integrity implication. The pagefile copy is derived evidence. The report is analytical output. Neither replaces the original image.

### 4.5 Correlating a hit with process artefacts

After finding a string, an examiner should ask what process could have produced it. Useful sources include the USN journal, prefetch files, event logs, and memory images. See [[LogFile-and-USNJrnl]] and [[Volatility-3]]. Record the correlation method and state uncertainty. A single pagefile hit is a lead, not a finding.

---

## 5. Advanced: timing, encryption, automation, and research

### 5.1 Building a swap-aware timeline

A timeline that includes swap must treat page writes differently from file writes. A pagefile has no per-page timestamps. The examiner can still record when the image was captured and when the file was last modified. Any statement about when a page was written must be qualified. If the case needs a time, look for the same content in a dated source such as an event log, a browser history record, or a snapshot.

### 5.2 Cross-source correlation

Correlate swap hits with process artefacts from memory and disk. A string found in pagefile and in a process dump supports that the process held the data. A string found only in pagefile has weaker support. A hibernation file can be compared with a memory image taken later; differences may show activity between the two points. Keep each comparison as a separate observation with its own hash.

### 5.3 Encrypted and compressed evidence

Encrypted swap is now common on Linux distributions with full-disk encryption. Windows pagefiles on BitLocker volumes are encrypted at rest. Hibernation files may be compressed and may include encrypted ranges. A tool that reports no strings has not proved that nothing was stored. Record the encryption state and the keys available. If keys are obtained lawfully, decrypt to a derived copy and search that copy.

### 5.4 Anti-forensic indicators

- `ClearPageFileAtShutdown` enabled after an incident may indicate an attempt to reduce residue.
- A paging file moved to another volume may be overlooked.
- Hibernation disabled with `powercfg /h /off` removes hiberfil.sys but may leave remnants in unallocated space.
- A small hiberfil.sys from Fast Startup is easy to mistake for an empty file.
- A compressed or encrypted swap area defeats naive string searches.

These are hypotheses. Configuration alone does not prove intent.

### 5.5 Automation and large-scale processing

For many machines, store each extracted pagefile as a separate derived object with a hash and a machine identifier. Run the same search rules across all objects and record rule versions. Deduplicate hits by hash to avoid repeated reporting of common system strings. Keep raw hits in a restricted store and promote only relevant findings into the report.

### 5.6 Limitations to state in reports

- Swap is a shared pool with no ownership metadata after page reuse.
- Page order does not follow event order.
- Overwriting is routine and unpredictable.
- Encryption and compression can hide all content.
- A string search finds only encodings it was designed to find.
- Shutdown and crash behaviour change what remains.
- Timestamps on the container file do not timestamp individual pages.

### 5.7 Research status

Kernel documentation confirms the existence and tuning of swap readahead through `vm.page-cluster` and the swap tendency through `vm.swappiness`. Microsoft documents hibernation types through `powercfg`. File signatures such as `SWAPSPACE2` are widely reported by tool developers, but exact header fields vary by kernel version. Verify the signature and layout against the captured sample before relying on a parser. Check current memory-analysis tool documentation before claiming support for hibernation or crash dump input, because plugin and layer support changes between releases.

---

## References

- [Linux kernel administration guide: /proc/sys/vm](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/vm.html) — Linux Kernel Organization. Accessed 2026-11-27.
- [mkswap(8) manual page](https://man7.org/linux/man-pages/man8/mkswap.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [swapon(8) manual page](https://man7.org/linux/man-pages/man8/swapon.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [Microsoft Learn: powercfg command-line options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: pagefile configuration](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/performance-tuning-tools/memory) — Microsoft. Accessed 2026-11-27.
- [Windows Hibernation File format documentation](https://www.libyal.org/) — Joachim Metz and libyal contributors. Accessed 2026-11-27.
- [Volatility 3 documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
