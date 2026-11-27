---
title: Memory Acquisition
aliases:
  - RAM Acquisition
  - Memory Image Collection
tags:
  - digital-forensics
  - evidence-collection
  - memory
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: intermediate
---

# Memory Acquisition

> [!info]+ Key idea
>
> Memory acquisition captures the contents of random access memory while a system is running. It preserves processes, connections, injected code, and encryption keys that disappear at power-off, and it must be verified like any other evidence.

## 1. Fundamentals: why memory is captured

Memory acquisition produces a memory image, a file that holds the contents of physical memory at one moment. The image is volatile evidence made persistent. It must happen before shutdown because random access memory loses its contents without power.

The value of memory comes from what it holds. A process list may reveal a program that is not on disk. An open network connection may reveal a remote address. Injected code may appear in memory only after a program unpacks itself. Decrypted documents and credentials may exist in memory while an application uses them. None of these are reliably available from a disk image.

RFC 3227 places memory in the second group of its example order of volatility, after registers and cache and before temporary file systems and disk. That placement is the reason memory capture precedes imaging in a live response. See [[Order-of-Volatility]] and [[Volatile-Evidence]].

Memory acquisition is a live acquisition technique. It requires the system to be running. It therefore shares the trust and contamination concerns of live response: tools must come from protected media, and the collector records every action. See [[Live-vs-Dead-Acquisition]].

The output is not the end of the process. A memory image is only useful with the correct operating system information. The analyzer needs a symbol table or profile that matches the system. Without it, the structures inside the image cannot be parsed. The memory forensics module at `06-Memory-Forensics/` covers this in depth.

> [!warning]+ Authorization boundary
>
> Memory can contain credentials and private data. Capture it only under explicit authorization and handle the resulting image as sensitive evidence. Never capture memory from a system you are not authorized to examine.

## 2. Technical internals: methods and layers

Memory acquisition methods differ by operating system and environment.

On Linux, a loadable kernel module can read physical memory and write it to a file or a device. The Linux memory extractor is one such tool. Loading a module changes kernel state, so the collector records the module name, version, and the fact that it was loaded. An alternative is acquisition through a hypervisor, which reads guest memory from outside the guest.

On Windows, dedicated acquisition tools write a memory dump through a driver. Tools change over time, so verify the current tool name and version before relying on it. The learning plan lists WinPmem alternatives rather than naming a single current tool. Record what was actually used.

On virtual machines, a hypervisor snapshot may capture memory and disk at one instant. This avoids running an agent inside a possibly compromised guest. The collector records the hypervisor version, snapshot type, and whether the guest was paused. The snapshot is a derived artifact.

On mobile devices, memory access is often restricted by the operating system and security hardware. NIST SP 800-101 Rev. 1, May 2014, is the published mobile forensics guide but predates modern devices. State that limit when relying on it.

Volatility 3 is a widely used analysis framework. Its documentation describes four building blocks: memory layers, symbol tables, translation layers, and plugins. A memory layer represents the raw bytes. A translation layer maps virtual addresses to physical offsets. A symbol table describes the structures of a particular operating system build. Plugins use those pieces to produce views such as a process list. See `06-Memory-Forensics/Volatility-Architecture.md` and `06-Memory-Forensics/Volatility-3.md`.

Verified Volatility 3 plugin names include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. Never assume a Volatility 2 plugin name exists in Volatility 3. Check the official documentation.

The diagram shows the acquisition and analysis chain.

```mermaid
flowchart TD
 A["Running system"] --> B["Acquisition tool or hypervisor"]
 B["Acquisition tool or hypervisor"] --> C["Raw memory image"]
 C["Raw memory image"] --> D["Hash memory image"]
 D["Hash memory image"] --> E["Match symbol table to OS build"]
 E["Match symbol table to OS build"] --> F["Volatility 3 plugin"]
 F["Volatility 3 plugin"] --> G["Derived artifact such as process list"]
 G["Derived artifact such as process list"] --> H["Finding with stated limits"]
```

The chain from image to finding has several steps. Each step produces derived evidence. The raw image and its hash remain the reference. A finding that cites a plugin output must identify the plugin name and the symbol table used.

## 3. Forensic analysis: supported claims and alternatives

A memory image supports statements about the state of memory at capture time. A process list derived from it shows processes present in the tracked structures. A network entry shows a socket recorded at that instant. A region flagged by a plugin shows memory with properties the plugin considers suspicious. These are observations about a snapshot.

A process list derived from one structure may be incomplete. Rootkits can alter kernel structures so that a tool misses a process. A plugin that reads a different structure may find the hidden process. A collector who relies on a single view should state that limit. RFC 3227 acknowledges that kernel-level rootkits can cause tools to give an incomplete picture.

A string found in memory is an observation. Calling it a password, a command, or a malware fragment is an interpretation. The string may be a left-over from an earlier action, a decoy, or coincidental binary data. State alternatives.

Injected code indicators are also interpretations. A memory region with executable and writable permissions may be legitimate. Just-in-time compilers and some applications create such regions. A finding must distinguish the observed property from the conclusion of malicious injection. The memory forensics module covers these artifacts in detail.

Encryption keys in memory are a special case. Finding key-like material does not show that it decrypted a specific volume. Correlation with an encrypted volume and a successful unlock supports that claim. Without it, state the uncertainty.

Cross-source correlation strengthens memory findings. Compare a process in memory with an executable on disk. Compare a connection with a packet capture. Compare a command line with a shell history. Agreement supports a conclusion; disagreement points to a gap or a manipulation. The log analysis and network forensics modules cover those sources at `08-Log-Analysis/` and `07-Network-Forensics/`.

Time handling matters. RFC 3227 asks collectors to note the difference between the system clock and UTC. Process and connection timestamps come from kernel structures and are subject to clock drift. Do not treat a process start time as proof of when a person acted.

## 4. Practical implementation: capture, hash, and examine

The examples are for an authorized disposable Linux virtual machine. Validation label: `NOT_TESTED`. Do not run them on production systems.

Record the operating system build before capture, because analysis needs a matching symbol table.

```bash
uname -a
cat /etc/os-release
date -u +'%Y-%m-%dT%H:%M:%SZ'
```

Purpose: record kernel version, distribution, and UTC time. Expected output is several short lines. Interpretation: these values guide symbol table selection. Limitation: a custom kernel may not have a matching symbol table available.

Capture memory with a Linux acquisition tool. The exact command depends on the tool and version, so verify it before use. The pattern below is illustrative, not a verified command for a specific tool.

```bash
sudo insmod /mnt/tools/lime.ko "path=/mnt/output/linux.mem format=raw"
```

Purpose: load a memory acquisition module that writes the raw image to the output directory. `insmod` loads a kernel module. The module option sets the output path and format. Expected output is a module load message or an error. Limitation: this is an illustrative pattern. Confirm the current tool syntax and module name before using it. Loading a module changes kernel state and must be recorded.

Hash the image.

```bash
sha256sum /mnt/output/linux.mem > /mnt/output/linux.mem.sha256
```

Expected output is written to a file. Interpretation: this is the integrity reference for all later analysis. Limitation: analysis must use a working copy, not this image.

A Python helper can record acquisition context. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Write acquisition context for a memory image as JSON."""
import json
from datetime import datetime, timezone
from pathlib import Path

OUTPUT = Path("/mnt/output/memory_acquisition.json")


def main() -> None:
    """Record identifiers, tool note, and UTC timestamps."""
    now = datetime.now(timezone.utc).isoformat()
    record = {
        "case_number": "CASE-2026-TRAIN-10",
        "evidence_id": "E-0100-MEM",
        "system_state": "powered on during capture",
        "capture_start_utc": now,
        "capture_end_utc": now,
        "timezone": "UTC+00:00",
        "acquisition_method": "kernel module in authorized disposable VM",
        "tool_name": "verify before use",
        "tool_version": "record observed version",
        "image_path": "/mnt/output/linux.mem",
        "hash_algorithm": "sha256",
        "verification_status": "hash recorded",
    }
    OUTPUT.write_text(json.dumps(record, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Objective: keep provenance with the image. Dependencies: Python 3.11 standard library. Installation: none. Structure: `main` writes one record. Execution: `python3 memory_context.py`. Expected output: a JSON file. Error handling: an unwritable directory raises an error. Integrity implications: the script writes only derived metadata. Limitations: one timestamp stands in for start and end, tool fields are placeholders. Replace them with observed values.

Examine a working copy with Volatility 3. These plugin names are verified against the official documentation.

```bash
python3 vol.py -f /mnt/output/linux.mem.working linux.pslist
python3 vol.py -f /mnt/output/linux.mem.working linux.pstree
python3 vol.py -f /mnt/output/linux.mem.working linux.ip.Addr
python3 vol.py -f /mnt/output/linux.mem.working linux.malfind
```

Purpose: list processes, show the process tree, list addresses, and flag suspicious memory regions. `-f` selects the working image. Expected output is plugin-specific tables. Interpretation: each row is derived from structures in the image. Limitation: the correct symbol table must be available. Record the plugin names and symbol table in notes.

## 5. Advanced topics: encryption, anti-forensics, and scale

Encryption is the strongest driver for memory acquisition. An unlocked volume often holds its key in kernel memory. Capturing it may allow later decryption of a storage image. A locked volume may hold no key, which changes the value of memory capture. Record the lock state observed at collection.

Anti-forensics targets memory. A tool may detect a known acquisition module and refuse to load it. A process may wipe its own memory on detection. A deadman switch may act when a debugger attaches. RFC 3227 warns about both untrusted tools and destructive triggers. The collector records the risk and the chosen sequence. There is no universal answer.

Symbol table availability is a practical limit. Volatility 3 needs a symbol table that matches the operating system build. A custom kernel or an unusual distribution may not have one. Analysis then stalls even though the image is good. Record the operating system build before capture to reduce this risk.

Virtual machines offer a cleaner path. A hypervisor can read guest memory without in-guest tools, avoiding the trust problem. But a snapshot changes hypervisor state and may pause the guest. Record the hypervisor version and snapshot settings. A memory image from a snapshot is a derived artifact with its own provenance.

Scale changes the workflow. A large incident may capture triage memory from many systems and full images from a few. Each capture needs an identifier, timestamps, hash, tool version, and symbol information. Automation helps, but a script that hides errors is worse than a manual record.

### Choosing an acquisition method by platform

The method depends on the platform and the trust environment. On Linux, a kernel module can read physical memory but changes kernel state when loaded. On Windows, a driver-based tool writes a dump through a documented interface. On a virtual machine, a hypervisor can read guest memory from outside the guest, avoiding in-guest tools. On mobile devices, operating system restrictions often limit memory access. Each method has a different trust and contamination profile.

Record the method beside the image. A reviewer should know whether the capture came from an in-guest tool, a kernel module, or a hypervisor. That knowledge affects how much trust to place in the result. A hypervisor view is independent of a compromised guest but may differ from what the guest saw. An in-guest tool is convenient but may be modified.

Tool availability changes over time. Verify the current tool name and version before relying on any command example. The learning plan deliberately lists WinPmem alternatives rather than one fixed recommendation. An illustrative command must be labelled as such. Never present an unverified command as a tested procedure.

### Symbol tables and profile matching

Volatility 3 reads structures inside a memory image using a symbol table. The table must match the operating system build. A kernel version recorded before capture makes that match possible. Without it, an analyst may have to infer the build from strings in the image, which adds uncertainty.

A custom kernel or an uncommon distribution may have no matching symbol table. Analysis then stalls even though the image is sound. Record this as a limitation. Do not claim that a plugin found nothing when the plugin could not run.

Record the plugin names actually used. Verified Volatility 3 names include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. A Volatility 2 name must not be assumed to work in Volatility 3. The memory forensics module at `06-Memory-Forensics/` covers the architecture in depth.

### Working-copy discipline for memory analysis

The memory image is the reference. Analysis uses a working copy. A plugin may write temporary files or crash, and a working copy absorbs that risk. Hash the reference image before analysis and hash the working copy before use. Record both values.

Derived artifacts such as a process table are outputs, not the evidence. Each output should carry the plugin name, the symbol table, the image identifier, and a UTC timestamp. A finding that cites a process list should point to that output. A reviewer can then re-run the plugin on a fresh working copy and compare.

A plugin that reports an empty result is not proof that no artifact exists. It may reflect a wrong symbol table, a plugin that does not cover the data class, or an anti-forensic technique. State that limit. The alternative explanations belong in the finding alongside the observation.

### Authorization and sensitivity of memory

Memory may contain credentials, private messages, and unrelated personal data. Authorization for a disk image does not automatically cover a memory capture. The collector confirms the scope before capture and handles the image as sensitive evidence. Access to the image is logged. See [[Evidence-Access-Control]].

Data outside the incident scope may appear in memory. The collector does not analyze it beyond what is necessary. RFC 3227 warns against intruding on privacy without strong justification. A record should state what was captured and why. That record helps a reviewer judge whether the collection stayed within scope.

### Acquisition context to record

A memory image without context is hard to use. Record the case number, the evidence identifier, the operating system name and build, the kernel version, the system state, the lock or encryption state, the acquisition method, the tool name and version, the start and end times in UTC, the timezone, the collector, the image format, the hash algorithm and value, and the storage location. Add the symbol table or profile chosen later during analysis.

The context record is derived evidence. Hash it and keep it with the image. A reviewer who receives only a dump file cannot know which build it came from. A reviewer who also receives the context can select the right symbol table and reproduce the plugin output.

Clock information matters. If the system clock differed from UTC, state the offset. RFC 3227 asks collectors to record clock drift. A process timestamp from memory can then be placed on a timeline with an explicit uncertainty. Treat it as an observed value, not proof of a person's action.

### Post-acquisition checks

After capture, verify the image hash and confirm the image opens with an analysis tool on a working copy. A dump that fails to parse may be truncated or may need a symbol table that is not yet available. Record the result of the check. If the image is unusable, record the failure and attempt capture again only if the system state still allows it.

Check that the output directory contains the expected files: the image, the hash file, the context record, and any tool log. A missing log removes information about errors. A manifest listing the files and their hashes makes the set explicit.

Finally, record the system's fate. Was it powered off after capture? Was it returned to service? Was it imaged afterward? The answer explains later artifacts and closes the volatile portion of the collection. A system returned to service after memory capture may have changed before any later disk image.

### Common mistakes

One mistake is powering off before capture. Memory is gone and cannot be recovered from the disk. Another is writing the image to the system under examination, which contaminates the source. A third is skipping the hash record and discovering later that the image changed.

A fourth mistake is assuming a plugin name from an older framework. Volatility 2 and Volatility 3 use different architectures. Verified Volatility 3 names include `windows.pslist`, `linux.pslist`, `linux.malfind`, and `linux.ip.Addr`. Check the official documentation before using any other name.

A fifth mistake is treating a plugin result as the evidence. The output is derived. The image and its hash remain the reference. A finding should name the plugin, the symbol table, and the working copy used, then state the limits. See [[Forensic-Examination-vs-Analysis]] for the observation and interpretation discipline; for a domain-specific treatment, use the memory forensics module at `06-Memory-Forensics/`.

## Summary

Memory acquisition captures running system state before it disappears. The image holds processes, connections, injected code, and possible keys. Capture comes early in the order of volatility and requires trusted tools, explicit authorization, hashing, and a working copy for analysis. Volatility 3 plugins turn the image into derived artifacts, but the raw image and its hash remain the reference. The workflow continues in the memory forensics module at `06-Memory-Forensics/`.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
