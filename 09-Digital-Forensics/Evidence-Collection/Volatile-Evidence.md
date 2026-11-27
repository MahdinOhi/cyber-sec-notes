---
title: Volatile Evidence
aliases:
  - Volatile Digital Evidence
  - Memory-Borne Evidence
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: intermediate
---

# Volatile Evidence

> [!info]+ Key idea
>
> Volatile evidence is data that changes quickly or disappears when power is removed. It includes memory, active processes, network connections, caches, and temporary file systems, and it must be captured before stable storage is imaged.

## 1. Fundamentals: what makes evidence volatile

Volatile evidence exists only while a system is running or for a short time after an event. The clearest example is random access memory, which loses its contents when power is removed. Other examples include processor registers, caches, routing tables, address resolution protocol caches, process tables, kernel statistics, open network connections, and temporary file systems.

Volatility is a property of the medium, not of the information. A document open in an editor exists in memory as volatile data and on disk as stable data. The memory copy may hold unsaved changes or the decryption key for an encrypted file. The disk copy may hold an older version. Neither is more "true" in a general sense. They are different states of the same logical object, and both may be relevant.

RFC 3227 places volatile sources near the top of its example collection order. Registers and cache come first, then routing and address resolution protocol caches, process tables, kernel statistics, and memory. Temporary file systems follow. This ranking exists because these sources are lost first. See [[Order-of-Volatility]] for the full sequence.

A beginner may ask why a process list matters if the same information appears in logs. The answer is that logs are created by the operating system and may be altered by a compromised system. A memory image captures the state of the machine at one instant, including data that no log records, such as injected code, command-line arguments, and decrypted content. It also has limits, discussed below.

Volatile evidence is central to live acquisition. A live acquisition captures data while the system runs. A dead acquisition works on powered-off storage. The two are complementary; see [[Live-vs-Dead-Acquisition]]. The fundamentals module note [[Volatile-vs-Non-Volatile-Evidence]] introduces the same distinction from the evidence-quality side.

## 2. Technical internals: what volatile sources contain

Random access memory holds several classes of forensic value.

Process data includes the process list, parent-child relationships, environment variables, command-line arguments, loaded libraries, and handles. These structures can show which program ran and how it was started. A suspicious command line may remain in memory after the process exits if a memory image is taken soon enough.

Network state includes active and listening sockets, established connections, and the address resolution protocol cache. This can link a process to a remote address. On Linux, socket structures live in kernel memory and are reachable through memory analysis tools.

Code and data in memory include injected code, unpacked malware, decrypted documents, and credentials held in plain text. A packed program may appear benign on disk but reveal its real code only after execution. This is one of the strongest reasons to capture memory.

Temporary file systems are memory-backed directories. On Linux, `/tmp` may be disk-backed and `/dev/shm` is typically memory-backed. On Windows, temporary profiles and page files can hold data that is later removed. These locations change quickly.

Registers and caches hold the smallest and fastest-changing values. They are rarely collected outside specialized incident response or virtualization environments. A hypervisor can read guest registers through its interfaces. Physical hardware capture of cache is uncommon in ordinary casework.

The diagram shows the relationship between volatile sources and capture.

```mermaid
flowchart TD
 A["Running system"] --> B["CPU registers and cache"]
 A["Running system"] --> C["Process and kernel structures"]
 A["Running system"] --> D["Network state"]
 A["Running system"] --> E["Memory resident code and data"]
 A["Running system"] --> F["Temporary file systems"]
 B["CPU registers and cache"] --> G["Hypervisor or specialized capture"]
 C["Process and kernel structures"] --> H["Live response tools"]
 D["Network state"] --> H["Live response tools"]
 E["Memory resident code and data"] --> I["Memory image"]
 F["Temporary file systems"] --> H["Live response tools"]
 G["Hypervisor or specialized capture"] --> J["Volatile evidence record"]
 H["Live response tools"] --> J["Volatile evidence record"]
 I["Memory image"] --> J["Volatile evidence record"]
```

The diagram separates three capture paths. Registers need specialized access. Process, kernel, and network state can be read with live tools. Full memory content needs a memory image. All three produce a record with a timestamp and tool identity.

Volatility 3 is a widely used framework for analyzing memory images. Its documentation describes memory layers, symbol tables, translation layers, and plugins. Verified plugin names include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, and `linux.ip.Link`. Mac plugins include `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. Do not assume a Volatility 2 plugin name works in Volatility 3. The names are part of the tool version record.

A live response tool reads volatile state from the running operating system. On Linux, commands such as `ps`, `ip route`, `ip neigh`, and `cat /proc/stat` provide process and network views. These commands rely on system libraries and system calls, which a rootkit may alter. RFC 3227 warns against trusting programs on the system under examination and recommends prepared tools on read-only media.

## 3. Forensic analysis: what volatile evidence supports

A memory image supports statement about the state of memory at capture time. A process list from that image shows which processes the operating system tracked at that instant. A connection entry shows a socket recorded at that instant. These are observations about a snapshot.

It does not prove when a process started in wall-clock terms. Process start times come from kernel structures and are subject to clock drift and timestomping-like manipulation. It does not prove who launched a process. It does not prove that the process list is complete, because kernel-level rootkits can hide processes from the structures that tools read. RFC 3227 acknowledges this limit directly.

A string found in memory is an observation. Calling it a password, a command, or a fragment of malware is an interpretation that needs context. The string may be a leftover from a previous action, a decoy, or a false positive from binary data. Alternative explanations must accompany the claim.

Decrypted content in memory is a special case. If an encrypted document is open, its plaintext may exist in a process's address space. A memory image can capture it. But the presence of plaintext does not show who opened the file or when. It shows that the bytes were present at capture time.

Cross-source correlation strengthens volatile findings. A process in memory can be compared with an executable on disk. A connection in memory can be compared with a packet capture. A command line in memory can be compared with a shell history on disk. Each comparison is a separate observation. Agreement supports a conclusion. Disagreement is a lead, not a failure.

The relationship between observation and assumption is critical here. "A process named X had an established connection to Y" is an observation from a verified image. "X exfiltrated data to Y" is a conclusion that needs traffic content, timing, and context. Do not promote the second into the first.

## 4. Practical implementation: capturing and examining volatile data

The examples below are for an authorized disposable Linux virtual machine. They are not for production systems. Validation label: `NOT_TESTED`.

Capture a rough volatile set with system utilities:

```bash
mkdir -p ~/forensics_lab/volatile_output
date -u +'%Y-%m-%dT%H:%M:%SZ' > ~/forensics_lab/volatile_output/start_utc.txt
ip route > ~/forensics_lab/volatile_output/routes.txt
ip neigh > ~/forensics_lab/volatile_output/arp.txt
ps auxww > ~/forensics_lab/volatile_output/processes.txt
cat /proc/stat > ~/forensics_lab/volatile_output/kernel_stats.txt
```

Purpose: record network and process state in order. `date -u` prints UTC. `ps auxww` prints full command lines. Expected output: text files in the output directory. Limitation: the tools are from the system under examination. A compromised system may lie.

A Python helper can label every artifact with a UTC timestamp and a hash. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Label volatile artifacts with UTC time and a SHA-256 digest."""
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

OUT = Path.home() / "forensics_lab" / "volatile_output"
ARTIFACTS = ["routes.txt", "arp.txt", "processes.txt", "kernel_stats.txt"]
BLOCK = 65536


def digest(path: Path) -> str:
    """Return a SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Write a manifest for the captured volatile artifacts."""
    records = []
    for name in ARTIFACTS:
        path = OUT / name
        records.append({
            "artifact": name,
            "captured_at_utc": datetime.now(timezone.utc).isoformat(),
            "hash_algorithm": "sha256",
            "hash_value": digest(path),
        })
    payload = {
        "case_number": "CASE-2026-TRAIN-08",
        "environment": "authorized disposable Linux VM",
        "timezone": "UTC+00:00",
        "records": records,
    }
    (OUT / "volatile_manifest.json").write_text(
        json.dumps(payload, indent=2) + "\n", encoding="utf-8"
    )


if __name__ == "__main__":
    main()
```

Objective: make each volatile artifact verifiable. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads in blocks; `main` writes a manifest. Execution: `python3 volatile_manifest.py`. Expected output is a JSON file. Error handling: a missing artifact raises an error. Evidence-integrity implications: inputs are read-only and output goes to the same separate directory. Limitations: timestamps are stamped when the manifest is built, not when each command ran. Run the script immediately after capture and record that fact.

Examine a memory image with Volatility 3. The commands below use verified plugin names from the official documentation.

```bash
python3 vol.py -f /mnt/output/linux.mem linux.pslist
python3 vol.py -f /mnt/output/linux.mem linux.pstree
python3 vol.py -f /mnt/output/linux.mem linux.ip.Addr
```

Purpose: list processes, show the process tree, and list network addresses from a Linux memory image. `-f` selects the image file. Expected output is plugin-specific tables. Interpretation: each row is a structure read from the image. Limitation: the correct symbol table must be available or the plugin cannot parse the image. Never substitute a Volatility 2 plugin name without checking the Volatility 3 documentation.

## 5. Advanced topics: anti-forensics, encryption, and scale

Anti-forensics targets volatile evidence directly. A rootkit may hide processes from the process list. A script may detect a capture tool and terminate. A deadman switch may wipe data when a network cable is removed. RFC 3227 warns about both untrusted tools and disconnection triggers. The collector responds with prepared trusted tools, careful ordering, and a written risk decision.

Encrypted volumes raise the value of memory capture. An unlocked volume often keeps its key in kernel memory. If the system powers off, the key is lost and the volume may become unreadable. Memory capture then comes before imaging. A locked volume may have no key in memory, which changes the priority. NIST SP 800-101 Rev. 1, May 2014, discusses mobile lock state, with the stated limit that it predates modern devices.

Scale changes the workflow. In a large incident, teams capture volatile triage data from many systems before deep imaging of a few. Standardized scripts reduce variation, but each run still needs its own identifier, timestamps, tool versions, and hashes. Central collection systems can receive the artifacts over an authenticated channel. The channel and the receiving system become part of provenance.

Virtualization adds both opportunity and risk. A hypervisor can read guest registers and memory without running tools inside the guest. This avoids untrusted in-guest utilities. But the snapshot itself changes hypervisor state, and the collector must record the hypervisor version and snapshot method. A guest that is paused during capture may have a different network state than a running one.

Long-term analysis of volatile evidence depends on preserving the raw image. Analysis should happen on working copies. A plugin run may produce derived tables, but those tables are not the evidence. The original image and its hash remain the reference. This separation is the same rule used for disk images in [[Forensic-Disk-Imaging]] and described in [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Interpreting a process list carefully

A process list is one of the most common volatile artifacts and one of the most overread. The list shows processes that a tool could observe through the structures it reads. It does not necessarily show every process that ran. A rootkit can alter the process structure so that a tool omits an entry. A process that started and exited between captures will not appear. A process name can be chosen to resemble a legitimate system process.

A careful finding states what was observed and which view produced it. "The `windows.pslist` output at capture time listed three processes" is an observation tied to a named plugin. "The system ran only three processes" is a broader claim that the observation does not support. The difference matters when a reviewer asks whether a hidden process could have existed.

Command-line arguments add value but also ambiguity. An argument string may contain a file path, a network address, or a password. Its presence in memory shows that the string was present at capture time. It does not show that the command succeeded, that the process was launched by a person, or that the string referred to a real file. Corroborate with disk artifacts and logs.

Process relationships are more informative than names. A tree can show a word processor spawning a command shell, which may be unusual. But a legitimate installer may do the same. State the observed relationship and then state the interpretation with alternatives. The memory forensics module at `06-Memory-Forensics/` covers process tree analysis in depth.

### Memory dump formats and tool selection

A memory image is stored in a dump format. A raw dump contains physical memory bytes in order. Other formats add metadata, compression, or a header that describes the system. The format affects which analysis tools can read the image and how hashes are computed. Record the format and the tool that produced it.

Tool selection depends on the operating system, privileges, and trust environment. A tool that requires a kernel module changes kernel state. A tool that runs in user space may have a limited view. A hypervisor-level capture avoids in-guest tools but requires control of the host. Each choice carries a different contamination and trust profile. Record the choice and its reason.

The hash of a memory image is computed the same way as any other file. Use SHA-256 on the image file and record the value before analysis. Analysis always uses a working copy. A plugin that crashes or writes temporary files must not touch the reference image.

Symbol tables are a practical dependency. Volatility 3 needs a symbol table matching the operating system build. If none is available, plugins cannot parse the structures. Record the kernel version and distribution before capture, as shown in the earlier command example, so a matching table can be obtained later.

### Correlation with disk and network evidence

Memory findings become stronger when combined with other sources. A process in memory can be compared with an executable on disk by hashing the loaded module. A connection in memory can be compared with a packet capture from the same period. A command line in memory can be compared with a shell history file. Each comparison is a separate observation that either supports or challenges the first.

Disagreement is informative. A process visible on disk but absent from memory may have exited before capture. A connection in memory with no packets in the capture may indicate the capture missed the interface. A command line in memory with no shell history entry may mean history was cleared or the command was run by a non-interactive process. Record the disagreement rather than discarding one source.

Time alignment precedes correlation. Memory timestamps come from kernel structures and may use a different clock than log files. RFC 3227 asks collectors to note clock drift and label times as UTC or local. Align the sources explicitly before claiming that two events happened at the same moment. A mismatch of seconds or minutes is common and must be explained.

### What memory cannot tell you

Memory is a snapshot, not a history. It shows the state at capture time, not the path that led there. A process running at capture may have started hours earlier or seconds earlier. A connection may have been established long before capture or retried automatically. A decrypted document in memory may have been opened by a person or by a background process. None of these sequences can be read directly from a memory image.

Memory also cannot tell you the provenance of a file it references. A path string in a process argument may point to a file that no longer exists, a file on a remote share, or a path invented by the program. The image shows the string. It does not validate the target.

Kernel-level anti-forensics further limits completeness. RFC 3227 notes that rootkits can cause tools to give an incomplete picture. A collector who relies on one structure or one plugin may see a partial view. State the number of views used and the possibility of hidden data.

These limits do not make memory worthless. They define the claims it can support. A careful finding says what the snapshot showed and what it did not show. That discipline is more valuable than a stronger sounding but unsupported conclusion.

### Lab practice and validation

A safe way to learn is a disposable Linux virtual machine. Capture process and network state with the commands in this note, then hash the outputs and build the manifest. Restart the machine and capture again. Compare the two sets. The differences are observations about change over time, not conclusions about any person.

A second exercise is to create a synthetic process with a distinctive command line, capture memory, and attempt to find the string. This requires a memory acquisition tool and a matching symbol table. If the plugin does not find the string, record the possible reasons: wrong symbol table, wrong plugin, or a process that exited before capture. The exercise teaches that a negative result is not proof of absence.

Validate every manifest with `python3 -m json.tool` and rehash the artifacts. An unreadable manifest is not a record. A hash that does not match the artifact points to a change that must be explained. These small checks are the same ones used in real cases at larger scale.

## Summary

Volatile evidence disappears quickly and must be captured early. It includes memory, processes, network state, caches, and temporary file systems. Live tools and memory images provide different views, and both have limits. Findings must separate observations from interpretations and state alternative explanations. The workflow continues with [[Non-Volatile-Evidence]] and with memory acquisition in the memory forensics module at `06-Memory-Forensics/`.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
