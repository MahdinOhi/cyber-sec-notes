---
title: Memory Acquisition Workflow
aliases:
  - RAM Capture
  - Volatile Memory Collection
tags:
  - digital-forensics
  - memory-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: intermediate
---

# Memory Acquisition

> [!info]+ Key idea
>
> Memory acquisition captures RAM before it changes or disappears. The method, tool version, and timing shape what the image contains, so the examiner must authorize the capture, record the environment, hash the result, and preserve the original untouched.

Memory is the most fragile evidence source on a running computer. It disappears when power is removed and changes continuously while the machine runs. A memory capture is therefore a race between the investigator and the system. The goal is not simply to copy bytes; it is to produce a defensible record of memory at a documented moment, with a clear chain from the source to the working copy used for analysis.

This note explains acquisition methods, the required workflow diagram, tool categories, documentation requirements, contamination risks, and validation. It connects to [[RAM-Architecture]], [[Physical-Memory]], [[Memory-Dump-Formats]], and the collection module in `03-Evidence-Collection/`. All procedures here are framed for authorized laboratory or incident-response environments.

## 1. Fundamentals: What Acquisition Means

### 1.1 A working definition

Memory acquisition is the process of creating a forensic copy of a computer's volatile memory. The copy, called a memory image or memory dump, preserves the state of RAM at one moment. The acquisition method determines which parts of memory are captured and what side effects occur on the source system.

Acquisition is distinct from analysis. Acquisition asks whether the copy is faithful and well documented. Analysis asks what the copy means. A perfect analysis cannot compensate for a poor capture, and a careful capture does not guarantee a correct interpretation. Keep the two activities and their records separate.

### 1.2 Why acquisition must happen early

The order of volatility ranks evidence by how quickly it changes. Registers and caches vanish first, RAM disappears on power loss, network state changes continuously, and disks persist. Memory sits near the top of this order. A machine that is shut down, rebooted, or even heavily used after an incident may lose the very evidence the examiner needs.

Practical consequences follow. Do not reboot a machine to "get a clean state" before capture. Do not run heavy analysis tools on the source, because they change memory. Decide what to collect before taking any disruptive action. Record the system clock, time zone, and synchronization state at the time of capture, because every later timestamp in the image will be interpreted against that clock.

### 1.3 Live versus dead acquisition

Live acquisition captures memory from a running system. It sees the current state but requires running software on the source, which changes memory to some degree. Dead acquisition uses artifacts left on persistent storage after shutdown, such as crash dumps, hibernation files, and paging files. These are stable and easier to handle, but they capture an earlier moment and may omit current state.

The two approaches complement each other. A live capture shows what is running now. A hibernation file may show a state from the last sleep. An examiner should collect both when authorized and describe each as a distinct source with its own time context.

### 1.4 Core terminology

- A memory image or dump is the file produced by acquisition.
- A live capture reads memory from a running system.
- A kernel driver is software that runs with privileged access to the operating system kernel.
- Direct memory access (DMA) lets a device read memory without the processor.
- A crash dump is a file written when a system fails, containing a snapshot of memory.
- A hibernation file is a file written when a system sleeps, containing memory so work can be restored.
- A write blocker prevents writes to a source; in memory acquisition the equivalent is minimizing tool side effects rather than hardware blocking.

> [!warning]+ Authorization first
>
> Live acquisition runs code on a system and can change its state. Do it only within written authorization that names the systems, time window, and methods. If the legal authority covers only dead disks, a live capture may exceed scope.

## 2. Technical Internals: Methods and the Required Workflow

### 2.1 Acquisition paths

Tools obtain memory through several paths, each with different trust and side effects:

- A kernel driver maps physical pages into a file. This is common on Windows and Linux. It runs with high privilege and may be blocked by security software.
- An operating system crash interface triggers a controlled dump. It is reliable but changes system state and may reboot the machine.
- A hibernation mechanism writes memory when the system sleeps. It is a passive source collected from disk.
- A hypervisor reads a virtual machine's memory from the host. It sees the guest from outside and may miss guest-internal state.
- A hardware interface uses direct memory access through a device. It bypasses the operating system but may be limited by hardware protections.

A software capture usually cannot avoid changing some memory, because the tool itself must be loaded. Examiners minimize this by using small, documented tools and by recording what changed. Hardware and hypervisor methods may reduce changes to the guest but introduce trust questions about the capturing layer.

### 2.2 The required memory acquisition workflow diagram

The diagram below shows the full acquisition chain from authorization to a verified working copy. It separates actions on the source from actions on the evidence.

```mermaid
flowchart TD
  A["Confirm written authorization"] --> B["Record clock time zone and system state"]
  B --> C["Choose method and tool version"]
  C --> D["Capture RAM to external storage"]
  D --> E["Hash image and record metadata"]
  E --> F{"Verify hash matches"}
  F -->|No| G["Record failure and recapture"]
  G --> D
  F -->|Yes| H["Store original read only"]
  H --> I["Create verified working copy"]
  I --> J["Analyze working copy and log access"]
```

The diagram has two important features. First, a failed hash leads back to recapture, not to analysis. Second, the original is stored read only and analysis happens on a working copy. Those steps implement the evidence-integrity rules that govern all forensic work. The loop at F is where many mistakes happen: a mismatch must be investigated, never ignored.

### 2.3 Tool categories

Tools fall into categories by target and method. For Windows, historical and current tools include winpmem-style drivers and commercial capture utilities. For Linux, LiME is a widely documented loadable kernel module that writes memory in a defined format, and AVML is another documented tool. For virtual machines, hypervisor facilities can export memory. The examiner should verify current availability and version from official project pages before relying on any tool.

> [!important]+ Verify tool status
>
> Some memory tools are maintained, others are historical. Do not assume a tool is current or available. Record the exact name and version used and cite the official source. Historical tools may still be valid for learning but need a warning in a report.

### 2.4 Image formats and metadata

A raw image is a plain copy of physical memory with no header. Formats such as the Expert Witness Format (EWF) or AFF4 can carry metadata such as acquisition time, tool version, and compression. Crash dumps and hibernation files have their own formats. The chosen format affects later parsing, so it must be recorded. [[Memory-Dump-Formats]] compares formats in detail.

Metadata to record at acquisition includes evidence identifier, source description, collector name, date and time, time zone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, and transfer history. This list mirrors the chain-of-custody requirements in the vault and must be complete before analysis begins.

### 2.5 Side effects and contamination

A live tool changes memory because it occupies space and allocates resources. The change is usually small relative to total memory, but it can matter. A tool may overwrite a region that held evidence. A capture written to the source disk can change that disk. Responsible practice writes the image to external storage, uses a small tool, and records the side effects. Contamination also occurs when the analyst copies files onto the source or runs commands that alter state. Avoid all of these.

### 2.6 Clock, time zone, and drift

The system clock supplies timestamps for structures in memory. If the clock is wrong or the time zone is unclear, the timeline is wrong. Record the clock reading, time zone, and synchronization state at capture. Network Time Protocol status gives a clue about synchronization. Never present a memory timestamp as the exact time a person acted; state the clock source and its uncertainty.

## 3. Forensic Analysis: Judging a Capture

### 3.1 Observable evidence

At acquisition time the examiner observes tool output, file size, and hash values. These are facts about the capture process. After acquisition, the examiner observes whether a tool can open the image and detect the operating system. A successful detection supports that the image contains decodable structures. It does not prove the image is complete or authentic.

### 3.2 Artifact creation and storage

The memory image is a derived evidence product created by the capture tool. It is not the original evidence, and it is not the same as a working copy. The original evidence is the running system. The forensic image is the captured file. The verified working copy is a duplicate used for analysis. Keeping these three distinct prevents accidental modification and clarifies what a hash covers.

### 3.3 Verification methods and reliability

Verification compares a hash computed at acquisition with a hash computed after storage and again before analysis. A match supports integrity, meaning the file did not change. It does not prove the capture method was correct or that the image is authentic. Reliability of the image content depends on the method: a kernel driver may miss regions protected by hardware, and a hypervisor capture may reflect host-side state.

### 3.4 Supported and unsupported conclusions

From acquisition records an examiner can support statements about what method was used, when the capture occurred, and whether the file changed. The examiner cannot prove that memory was captured before any relevant event, cannot prove that every region was included, and cannot use a hash to prove authenticity. Claims about activity inside the image belong to analysis and must cite the structures examined.

### 3.5 Alternative explanations

A gap in an image can come from a tool limitation, a protected region, or a hardware restriction. A mismatch between reported RAM and image size can come from a partial capture or from reserved regions. A timestamp that seems wrong can result from clock drift or time zone confusion. List these alternatives before drawing conclusions about tampering.

### 3.6 Correlation with other sources

Acquisition records should be checked against system inventory, which states installed RAM and operating system build. They should be checked against disk sources such as paging and hibernation files, which provide earlier snapshots. Logs and network captures provide external time anchors. [[Memory-Timeline-Analysis]] develops cross-source timing.

## 4. Practical Implementation: A Documented Capture in a Lab

### 4.1 Objective and dependencies

The goal is to capture memory from an authorized Linux laboratory virtual machine and document the result. The example uses LiME, a documented loadable kernel module. The host and guest are test systems with no personal data. Commands are illustrative of the method; exact module names and paths depend on the build and must be confirmed against official documentation.

Confirming prerequisites and loading the capture module:

```bash
uname -r
sudo insmod ./lime.ko "path=/lab/capture/mem.raw format=raw"
ls -lh /lab/capture/mem.raw
```

The first command prints the running kernel release, which determines the required module build. The second loads the module and asks it to write a raw memory image to the given path. It requires root privileges. The third lists the resulting file. Expected output is a kernel version string, no output on successful load, and a file listing. Interpretation: a file of plausible size confirms the module ran. Common errors include a module built for the wrong kernel version or a blocked module load. The forensic relevance is that the tool and version must match the kernel. This is an authorized lab procedure only.

### 4.2 Hashing and manifest in Python

This script computes a SHA-256 hash of the capture and writes a manifest as JSON text in a separate output directory. It uses standard library only and opens the image read-only.

```python
from pathlib import Path
import hashlib
import json

image = Path("/lab/capture/mem.raw")
out = Path("/lab/manifest/capture.json")
digest = hashlib.sha256()
with image.open("rb") as handle:
    for chunk in iter(lambda: handle.read(1024 * 1024), b""):
        digest.update(chunk)

record = {
    "evidence_id": "LAB-MEM-001",
    "tool": "lime",
    "tool_version": "record-from-build",
    "format": "raw",
    "size_bytes": image.stat().st_size,
    "sha256": digest.hexdigest(),
}
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text(json.dumps(record, indent=2), encoding="utf-8")
print(json.dumps(record, indent=2))
```

The script streams the file through SHA-256, builds a record with identifier, tool, format, size, and hash, and writes it as JSON. Expected output is the record printed to the screen and a file in the manifest directory. Interpretation: the hash is the value to verify later. The manifest is derived output, not evidence. Validation label: `NOT_TESTED`. Limitations: the tool version field is a placeholder that must be filled from the actual build; never leave placeholders in casework.

### 4.3 Verifying the image

A simple verification recomputes the hash and compares it with the manifest:

```python
record = json.loads(out.read_text(encoding="utf-8"))
check = hashlib.sha256()
with image.open("rb") as handle:
    for chunk in iter(lambda: handle.read(1024 * 1024), b""):
        check.update(chunk)
print("match", check.hexdigest() == record["sha256"])
```

This script reads the manifest, recomputes the hash, and prints a boolean. Expected output is `match True` when the file is unchanged. Interpretation: a match supports integrity only. A mismatch stops analysis and triggers a recorded investigation. Evidence integrity is preserved because all reads are binary read-only.

## 5. Advanced: Hardware, Virtualization, and Scale

### 5.1 Hardware-based acquisition

Hardware methods use direct memory access through an interface to read memory without running code on the target. Historically FireWire allowed this, but modern systems often block it with input-output memory management units. Thunderbolt and specialized forensic hardware exist. These methods reduce software side effects but depend on hardware support and physical access. They must be validated on the exact hardware and are subject to legal authority for physical access.

### 5.2 Virtual machine acquisition

For a virtual machine, the examiner can capture from inside the guest with a guest tool or from the host through the hypervisor. Guest capture sees the guest's view but modifies the guest. Host capture can avoid guest modification but must be interpreted at the correct layer. Snapshot files may contain memory along with device state. Record the hypervisor name, version, and the exact method used. Nested virtualization adds another layer and another set of limits.

### 5.3 Large memory and time pressure

Systems with hundreds of gigabytes of memory produce large images. Writing to external storage can take significant time, during which the machine continues to change. Examiners must balance completeness against delay. Streaming formats and compression reduce size but add processing steps that must be documented. Plan storage capacity before arrival and test throughput in the lab.

### 5.4 Anti-forensic and hardening effects

Security products may detect and block memory capture drivers. Hardware protections may prevent reading certain ranges. An attacker with kernel access may interfere with the capture. A failed or partial capture should be recorded honestly, not presented as complete. Consider collecting passive sources such as hibernation and paging files when a live capture is blocked.

### 5.5 Research and validation

Acquisition tools change. New operating system versions add protections that break old drivers. An examiner should test the tool on a laboratory system matching the target before casework, record the result, and keep a copy of the exact tool build. Published comparisons provide guidance but do not replace validation.

## Summary

Memory acquisition preserves RAM as a forensic image. Use an authorized method, record the clock and environment, minimize side effects, hash the image, and analyze only a verified working copy. Live capture shows current state; dead sources show earlier states. Method and tooling determine completeness and trust. The next note compares the file formats that hold captured memory.

## References

- [LiME Documentation](https://github.com/504ensicsLabs/LiME) — 504ensics Labs. Accessed 2026-11-27.
- [AVML Documentation](https://github.com/microsoft/avml) — Microsoft. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [SWGDE Best Practices for Digital Evidence](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
