---
title: Memory Acquisition Lab
aliases:
  - Volatility Memory Acquisition Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - acquisition
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Memory Acquisition Lab

> [!info]+ Key idea
>
> In this lab you create a synthetic memory image on a disposable virtual machine, hash and preserve it, and produce a working copy for analysis. The exercise teaches that acquisition is a documented, repeatable process and that the original image is never the file you analyze.

## Lab Title

Memory Acquisition with a Documented Tool on a Disposable Virtual Machine.


## Objective

The objective of this lab is to practice memory acquisition on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic Linux command-line skills and a conceptual understanding of volatile evidence from [[Memory-Acquisition-Workflow]] and [[Memory-Dump-Formats]].

## Estimated Completion Time

Three to four hours, plus virtual machine preparation time. Symbol preparation for later analysis can add another hour.

## Learning Objectives

After completing this lab, the learner can:

1. Explain why memory is collected before power-off.
2. Acquire a memory image from an authorized disposable system with a documented tool.
3. Record an evidence identifier, source, collector, date, time, timezone, method, tool name, and version.
4. Calculate and verify a cryptographic hash of the original image.
5. Separate original evidence, forensic image, verified working copy, derived evidence, and analytical output.
6. Explain why a matching hash supports integrity but does not prove authenticity or correct collection.
7. Write a short acquisition record that another examiner can review.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

A training laboratory reports unusual behavior on a disposable Linux virtual machine. The machine was created for this exercise and contains only synthetic data. The laboratory supervisor asks for a volatile evidence capture before the machine is shut down. You must acquire memory, preserve the image, and hand a verified working copy to an analyst who will use Volatility 3. The acquisition must be documented well enough that a reviewer can repeat the steps.

The scenario is entirely synthetic. No real person's data is involved. No production system is touched.

## Evidence Description

The primary evidence is a volatile memory image captured from the disposable virtual machine. The image contains the operating system kernel's view at the moment of capture. It may contain process structures, shell history buffers, and interface configuration created by the lab setup script. A secondary artifact is the acquisition tool's own log, which records the tool name, version, parameters, and capture result.

The image is not a complete record of everything that happened on the machine. It is a snapshot of physical memory at one instant, shaped by the acquisition method and the container format used by the tool.

## Evidence Identifiers

Use the following identifiers in this lab. Replace the sample values with the values created in your own run.

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-001` |
| Evidence identifier | Unique item reference | `MEM-0001` |
| Source system | Authorized disposable VM | `vm-lab-mem-01` |
| Image filename | Acquired file | `mem-0001.lime` |
| Hash algorithm | Algorithm used for integrity | `SHA-256` |
| Collector | Person performing acquisition | `<your name or lab alias>` |
| Timezone | Timezone of recorded times | `UTC` |

Never reuse an evidence identifier from another case. Never place real personal information in a lab record.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Perform this lab only on a virtual machine you created for the exercise, or on a synthetic image supplied by the course. Do not acquire memory from a host, a shared machine, a cloud instance, or any system without explicit written permission.

Scope boundaries:

- In scope: the disposable virtual machine, its guest memory, and lab-created files.
- Out of scope: the host operating system, other virtual machines, network segments, and any personal data.
- Authority: the lab instructions constitute permission for the disposable machine only.
- Stop condition: if the acquisition tool reports an error that suggests partial output, stop and restart on a fresh disposable machine rather than reusing a questionable image.

## Required Software

- A virtualization application capable of running a disposable Linux guest.
- A Linux guest with a matching kernel header or debug package if a kernel module acquisition tool is used.
- A documented acquisition tool such as LiME (Linux Memory Extractor) or another tool approved by the course.
- A hashing utility such as `sha256sum` or PowerShell `Get-FileHash`.
- Volatility 3 for the later analysis handoff.
- A text editor for the acquisition record.

Optional tools include a write blocker concept for disk evidence and a manifest generator written in Python. The lab does not require internet access after software is prepared.

## Tool Versions

Record the exact versions in your notes. The table below is a template, not a statement of tested versions.

| Tool | Version field | Where to record |
|---|---|---|
| Acquisition tool | `<from tool --version or package manager>` | Acquisition record |
| Linux guest kernel | `<from uname -r>` | Acquisition record |
| Hash utility | `<from --version>` | Acquisition record |
| Volatility 3 | `<from vol --version>` | Analysis handoff |
| Python | `<from python --version>` | Script manifest |

Do not claim a tool version you did not observe. If a tool does not expose a version flag, record the package version and the source URL.

## Lab Architecture

The lab has four storage areas. Each has a different purpose and access rule.

```mermaid
flowchart TD
  VM["Disposable Linux VM"] -->|"acquisition tool"| ORIG["Original image: read-only after capture"]
  ORIG --> HASH["Hash and record"]
  HASH --> COPY["Verified working copy"]
  COPY --> VOL["Volatility 3 analysis"]
  VOL --> OUT["Derived output and reports"]
  ORIG --> STORE["Evidence storage"]
  COPY --> WORK["Analysis workspace"]
```

The original image moves to evidence storage immediately after hashing. The working copy lives in the analysis workspace. Volatility reads only the working copy. All derived output, including logs and Python results, stays in the analysis workspace. This separation prevents accidental modification of evidence.

## Dataset Source

The primary dataset is created by the learner. A lab setup script starts a disposable virtual machine, creates synthetic files, launches a few harmless processes, and runs a simple shell command. The learner then captures that machine's memory. Because the learner creates the data, there are no third-party licensing conditions for the dataset itself.

Alternative course-supplied datasets may come from the Volatility Foundation sample images, NIST CFReDS, or Digital Corpora. Before using any of them, check the exact dataset page for source, license, and redistribution terms. Do not assume that a dataset is free or redistributable. Record the source URL and license text in the lab notes.

## Dataset Licensing Information

Learner-created synthetic data: the learner created the virtual machine and the files inside it. No real personal data is included. The learner may use the resulting image for this exercise. If the image is shared with classmates, remove any credentials and confirm that the course permits redistribution.

Third-party datasets: license terms differ by dataset and by host organization. NIST CFReDS and Digital Corpora publish per-dataset information; check the specific item, not just the site. Volatility Foundation sample images may carry usage conditions. This lab does not assert a specific license for any external dataset. Verify terms before download and record the exact wording in the lab notes.

## Setup Instructions

1. Create a disposable virtual machine with a Linux guest. Use a fresh virtual disk.
2. Confirm that the guest has no real user data. Add only synthetic files created for the lab.
3. Install the acquisition tool in the guest. If a kernel module is used, install the header or debug package that matches the running kernel exactly.
4. On the host or an authorized storage location, create three directories: `original`, `working`, and `analysis`.
5. Confirm free disk space is at least three times the expected image size.
6. Record the guest kernel version, tool version, current date, time, and timezone.
7. Start the synthetic activity in the guest, such as a harmless command and a short-lived process.

Do not connect the guest to a network that contains real systems. Keep the machine isolated.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Assign the evidence identifier before capture.
2. Capture memory to the `original` directory on authorized storage.
3. Immediately calculate the SHA-256 hash of the original image.
4. Record the hash value, tool name, version, parameters, collector, date, time, and timezone.
5. Copy the original image into the `working` directory.
6. Hash the working copy and verify that both values match.
7. Set the original image to read-only at the file system level where supported.
8. Do not open the original image with any analysis tool after verification.

A matching hash supports integrity of the copy. It does not prove that the image was collected correctly or that it contains authentic system state. State this distinction in the record.

## Step-by-Step Procedure

1. Record the case identifier, evidence identifier, source system, collector, timezone, and start time in a text file.
2. In the guest, load the acquisition tool using its documented parameters and write the image to the prepared storage location.
3. Confirm that the tool reported a completed capture and note any warnings.
4. Calculate the SHA-256 hash of the original image.
5. Write the acquisition record with all required fields.
6. Copy the original image into the working directory.
7. Recalculate the hash of the working copy and compare it with the original.
8. Mark the original read-only and store it separately.
9. Run a single read-only Volatility command against the working copy to confirm it is usable.
10. Write a short handoff note for the analyst.

## Commands and Code

```bash
# Purpose: create the three storage areas for this exercise.
# Installation: none; run in an authorized lab directory.
# Privileges: normal user.
mkdir -p /cases/LAB-MEM-2026-001/original
mkdir -p /cases/LAB-MEM-2026-001/working
mkdir -p /cases/LAB-MEM-2026-001/analysis
```

The comments explain purpose, installation, and privileges. Expected output is no output on success. An error usually means the parent directory is missing or permissions are insufficient.

```bash
# Purpose: capture RAM on an authorized disposable Linux VM with LiME.
# Installation: LiME module matching the running guest kernel.
# Privileges: root in the guest. Verify exact parameters in current project documentation.
sudo insmod ./lime.ko "path=/mnt/evidence/mem-0001.lime format=lime"
```

The command loads the kernel module and writes the capture to the prepared location. The `path` parameter names the output file. The `format` parameter selects the LiME container format. Use only on the disposable guest. Expected output is module load messages. Common errors include a module built for the wrong kernel and a full destination disk. If any error occurs, discard the partial image and start with a fresh guest.

```bash
# Purpose: hash the original image and record the value.
# Installation: coreutils on Linux.
# Privileges: read access to the original image.
sha256sum /cases/LAB-MEM-2026-001/original/mem-0001.lime > /cases/LAB-MEM-2026-001/original/mem-0001.sha256

# Purpose: create and verify a working copy.
cp /cases/LAB-MEM-2026-001/original/mem-0001.lime /cases/LAB-MEM-2026-001/working/mem-0001.lime
sha256sum /cases/LAB-MEM-2026-001/working/mem-0001.lime > /cases/LAB-MEM-2026-001/analysis/working_copy.sha256
```

The first command writes the original hash file into the original directory. The second copies the image, and the third hashes the copy into the analysis directory. Compare the two digest values. They must match. If they differ, discard the working copy and recopy from the original.

```python
import hashlib
from pathlib import Path
from datetime import datetime, timezone

original = Path("/cases/LAB-MEM-2026-001/original/mem-0001.lime")
working = Path("/cases/LAB-MEM-2026-001/working/mem-0001.lime")
report = Path("/cases/LAB-MEM-2026-001/analysis/acquisition_check.txt")

def digest(path):
    sha = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            sha.update(chunk)
    return sha.hexdigest()

original_hash = digest(original)
working_hash = digest(working)
lines = [
    f"checked_at_utc: {datetime.now(timezone.utc).isoformat()}",
    f"original_sha256: {original_hash}",
    f"working_sha256: {working_hash}",
    f"match: {original_hash == working_hash}",
]
report.write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Validation status: NOT_TESTED. The objective is an independent verification of the working copy. Dependencies are the Python standard library. Installation is not needed. The script reads both images and writes only to the analysis directory. Key functions are `hashlib.sha256()` and chunked reading. Expected output is four lines including a boolean match result. An error such as `FileNotFoundError` indicates a path mistake. A limitation is that the script verifies copy integrity only; it cannot verify collection correctness.

```bash
# Purpose: confirm the working copy is usable by Volatility 3.
vol -f /cases/LAB-MEM-2026-001/working/mem-0001.lime -l > /cases/LAB-MEM-2026-001/analysis/plugin_list.txt
```

Expected output is a plugin list file. An error means the framework cannot read the container or the installation is incomplete. This read-only check does not validate symbol matching.

## Expected Output

The learner should produce:

1. One original image file and its SHA-256 hash file.
2. One verified working copy and its hash record.
3. A text acquisition record containing identifier, source, collector, date, time, timezone, method, tool name, version, hash algorithm, hash value, and verification status.
4. A Python-generated check report in the analysis directory.
5. A Volatility plugin list saved as derived output.

No output in this lab is captured tool output supplied by the course. Every value comes from the learner's own run. Illustrative identifiers in this note are templates, not observations.

## Technical Explanation

### Why order of volatility matters

Evidence that changes quickly must be collected before evidence that changes slowly. Random access memory changes as processes run, sockets open, and the operating system schedules work. A disk file usually persists after the system stops. The order of volatility therefore places memory capture ahead of disk imaging when both are possible. In this lab the machine is disposable, so the risk of changing state is acceptable and the exercise is safe. On a real system, the decision to acquire live memory must be authorized and documented because the tool itself changes some memory.

### What the container format contributes

A raw capture stores physical bytes in sequence. A structured format such as LiME (Linux Memory Extractor) stores chunks with headers that describe the physical address range of each chunk. The data layer in Volatility reads those headers so that a physical address can be translated into a file offset. Without that translation, a plugin would read bytes from the wrong location. The container format is therefore part of the evidence: a change to the header changes how the image is interpreted.

Acquisition tools may also record a digest or a timestamp in the container. Do not treat metadata written by the tool as proof that the capture is complete. Verify the file hash and compare it with the acquisition record. Completeness is a separate question answered by the tool's success message, the absence of warnings, and the later ability of Volatility to read layers.

### Hash verification in detail

A cryptographic hash maps a file of arbitrary size to a fixed-length value. A change to any byte almost certainly changes the value. In this lab, the original image hash is written at capture time and the working copy hash is calculated later. Equality supports the statement that the working copy is unchanged. It does not establish that the original image was collected from the intended system, that the system state was authentic, or that no one altered data before capture.

Hash verification also detects accidental errors. A partial copy, a wrong path, or a storage fault produces a mismatch. When a mismatch occurs, preserve both files and report the result. Do not overwrite the working copy with a new copy until the mismatch has been documented.

### Acquisition-side changes

Loading a kernel module places code and data in the guest's memory. The capture therefore contains some artifacts created by the acquisition tool itself. This is a known limitation, not a reason to avoid acquisition. The analyst records the tool name and version so that tool-created artifacts can be recognized later. In this lab the harmless test processes are documented, which makes it easier to separate lab activity from tool activity.

### Handoff considerations

The analyst who receives the image needs more than a file. The handoff record should include the evidence identifier, hash, operating system family, tool name and version, capture method, date, time, timezone, and any warnings. It should also state that the original image was stored separately and that all analysis must use the working copy. A handoff without these facts forces the analyst to guess, and guessing is not acceptable in forensic work.

Memory acquisition captures physical memory before power removal. The order of volatility places RAM above disk data, so memory is collected early. A kernel module tool such as LiME runs inside the guest and writes pages to a file. A container format records where each chunk belongs, so the data layer in Volatility can translate physical addresses into file offsets.

The capture is a snapshot. Pages that were swapped out at capture time may not be present. The acquisition tool may alter some memory because it loads code into the guest, which is a known and documented limitation. The image is therefore a best-effort record of state, not a perfect copy of all memory.

Hashing provides a numerical fingerprint. If the working copy hash equals the original hash, the copy is unchanged. This supports integrity of the copy. It does not prove that the image is authentic, that the tool behaved correctly, or that no pre-capture tampering occurred. Those claims need separate evidence and documentation.

## Evidence Interpretation

The observation is that a file was produced, hashed, and copied with matching digests. The interpretation is that the working copy is suitable for analysis. The assumption would be that the image faithfully represents the guest's memory. That assumption is not proven by the hash. Record it as an assumption.

During the Volatility check, a plugin list confirms that the framework started. It does not confirm that a symbol table matched. Symbol verification belongs to the analysis handoff and is covered in [[Volatility-Symbol-Tables]].

## Alternative Explanations

- A mismatched hash may indicate a copy error, a tool writing to the file during copy, or a storage fault. It does not by itself indicate tampering.
- A failed Volatility read may indicate an unsupported container, a truncated capture, or an incomplete installation.
- Missing artifacts during later analysis may reflect incomplete capture rather than absence of activity.
- A warning from the acquisition tool may be harmless or may indicate partial collection. Investigate before reuse.

## Validation Procedure

1. Compare the two hash values in the Python report. They must match.
2. Confirm the acquisition record contains every required field.
3. Confirm the original image is read-only and stored separately.
4. Confirm the working copy is the file used by Volatility.
5. Confirm the plugin list file was produced from the working copy path.
6. Have a second learner repeat the hash from the original image and compare results.

If any check fails, document the failure and start a new acquisition on a fresh disposable machine. Do not repair records by editing them silently.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- The lab uses a synthetic virtual machine, so it does not reproduce physical hardware acquisition.
- Kernel module acquisition changes some guest memory.
- The image may omit swapped pages.
- Tool syntax and versions change; verify flags in current documentation.
- The exercise does not cover encrypted guests or cloud snapshots.
- A matching hash does not establish authenticity or correct collection.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Stop and delete the disposable virtual machine after the image is preserved.
2. Keep the original image and its record in the evidence area.
3. Remove temporary files from the guest mount point.
4. Keep derived output in the analysis directory.
5. Do not delete the acquisition record. It is part of the lab deliverable.
6. If the image contains any generated credentials, remove them before sharing the image.

## Review Questions

1. Why is memory collected before disk evidence when the system is running?
2. What does a matching SHA-256 value prove, and what does it not prove?
3. Why must the original image never be opened by an analysis tool?
4. Name five fields that belong in an acquisition record.
5. How does a container format help a Volatility data layer read the image?
6. What would you do if the working copy hash did not match the original?

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [LiME repository](https://github.com/504ensicsLabs/LiME) — LiME contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
