---
title: Guymager
aliases:
  - Guymager Forensic Imager
  - Guymager E01 Imager
tags:
  - digital-forensics
  - disk-forensics
  - forensics-tools
  - acquisition
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk Imaging Tools
difficulty: intermediate
---

# Guymager

> [!info]+ Key idea
>
> Guymager is a free, graphical forensic imager for Linux that writes EWF, AFF, and dd images while computing hashes in parallel. It is fast and easy to use, but it does not write-block, so the examiner must control the source device before starting an acquisition.

This note follows the five depth levels used across the digital forensics vault: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Command output shown here is illustrative, not captured. Code validation is `NOT_TESTED` because no commands were run while writing. All procedures assume an authorized laboratory disk or a system for which explicit acquisition permission exists.

> [!warning]+ Do not attach evidence directly to a writable system
>
> Guymager does not provide write blocking. Connect the source through a hardware write blocker, or verify that the source is a disposable lab disk. Never mount the source read-write. Never run the imager against a device that is still in use as evidence.

---

## 1. Fundamentals: Definition, Purpose, and Place in Acquisition

### 1.1 What Guymager is

Guymager is a forensic acquisition program with a Qt-based graphical user interface. The Debian manual page describes it as a program capable of producing image files in EWF, AFF, and dd format. Its stated strengths are an easy user interface, high imaging speed, and an extended acquisition information file. The manual also states that the internal structure uses separate threads for reading, hash calculation, and writing, plus a parallelized compression engine. The two named hash algorithms are MD5 and SHA-256. The author named in the manual is Guy Voncken.

A forensic imager copies the bytes of a storage device into a file. A raw, or dd, image is a byte-for-byte copy with no container features. An EWF image, commonly called E01, stores the same bytes in compressed blocks with metadata and integrity data. AFF is another container format. Guymager lets an examiner choose among these outputs from a single interface.

### 1.2 Why such a tool exists

Disk imaging solves two problems at once. First, it preserves a stable copy so that examination never touches the original. Second, it creates a verifiable object that can be hashed, transferred, and stored. A raw `dd` command can make a copy, but it offers no case metadata, no per-block checks, and no built-in hash record. The examiner must supply all of that separately. Guymager packages these features into a guided workflow.

The tool matters in cybersecurity work because acquisition is the first step that can permanently damage a case. A wrong device selection, a missing write blocker, or an unrecorded hash can make later analysis unusable. A graphical imager reduces some errors by listing devices and asking for case details before writing. It does not remove the need for a documented procedure.

### 1.3 What Guymager does not do

Guymager acquires. It does not analyze file systems, carve deleted files, reconstruct timelines, or interpret artifacts. After acquisition, the image goes to tools such as [[The-Sleuth-Kit]], [[Autopsy]], or a dedicated analysis platform. Verification of an E01 image can be performed with `ewfverify`, described in [[ewf-tools]]. The separation matters: the acquisition tool is trusted for copying bytes, and the analysis tool is trusted for interpreting them.

Guymager also does not write-block. The manual states that it should be run with root privileges because ordinary users cannot access physical devices. Root access gives read and write capability. The examiner must add a hardware write blocker or use a disposable device. This is a trust boundary that the tool does not enforce.

### 1.4 Origin, status, and licensing

The official project site could not be fetched during research, so current release information is not verified here. The manual page distributed with Debian testing is dated 2026-02-28 and refers to package version 0.8.13-3. That shows the tool is still packaged in a major distribution, but it does not prove the pace of upstream development. The exact license should be confirmed from the installed package metadata or the project repository before any redistribution. This note does not claim a specific license.

> [!note]+ Status statement
>
> Verified: Guymager is packaged in Debian testing with a manual dated 2026-02-28. Not verified: the current upstream release, the license text, and continued feature development. Confirm these from the package metadata and the official project before casework.

### 1.5 Output formats at a glance

| Output | Container features | Compression | When an examiner chooses it |
|---|---|---|---|
| dd / RAW | None beyond the bytes | None | Maximum compatibility with analysis tools, simple hashing |
| EWF / E01 | Case metadata, per-block checks, stored hash, error records | Lossless, per block | Standard forensic workflow, segmented storage, integrity checks |
| AFF | Container features vary by implementation | Implementation dependent | Environments that already use AFF tooling |

The manual names AFF but not AFF4. AFF and AFF4 are related but distinct formats. This note does not claim that Guymager writes AFF4. See [[AFF-and-AFF4-Concepts]] for the conceptual difference.

### 1.6 Why hashes are computed during acquisition

Guymager computes MD5 and SHA-256 while it reads. Hashing at acquisition time gives the examiner a value for the source bytes before the image is moved or processed. A later hash of the decoded image can be compared with that value. A match supports the statement that the decoded bytes are unchanged. It does not prove authenticity, correct device selection, or that hidden areas of the device were captured. [[Cryptographic-Hashing]] and [[Hash-Verification]] explain the limits in more detail.

### 1.7 Role in the investigation lifecycle

[[Digital-Forensic-Investigation-Lifecycle]] places acquisition between identification of evidence sources and verification of integrity. Guymager operates in that step. Its output feeds verification, then examination of a working copy. A report should name the tool, the version, the source identifier, the output format, the hash algorithms, and whether a write blocker was used. Without those details, another examiner cannot repeat the acquisition.

---

## 2. Technical Internals: Architecture, Threads, Formats, and Logs

### 2.1 Processing pipeline

The manual describes separate threads for reading, hash calculation, writing, and compression. This is a producer-consumer design. One thread reads sectors from the source. Hash threads consume those bytes and update digest states. A compression thread reduces blocks when a compressed format is selected. A writer thread places the result on the destination disk. The threads run concurrently, so a slow disk in one stage does not always stop the others.

```mermaid
flowchart TD
  A["Source device through write blocker"] --> B["Read thread"]
  B --> C["Hash thread MD5 and SHA256"]
  B --> D["Compression thread"]
  C --> E["Write thread"]
  D --> E
  E --> F["EWF AFF or dd image on separate disk"]
  F --> G["Acquisition info file"]
  G --> H["Log file"]
```

The diagram shows that the source is read only. Hashes and compressed data are derived outputs. The acquisition information file and the log file are records of the operation. They are not part of the evidence image and must be preserved separately.

### 2.2 Effect of parallelism

Parallelism increases speed on multi-core machines, which the manual explicitly notes. It also creates a documentation requirement. The examiner records the compression thread count if it was changed from the default, because the setting affects performance and the configuration record. It does not change the decoded bytes. A compressed image with a different thread count should decode to the same sectors as an uncompressed image of the same source.

Parallel reading can affect some devices. A failing drive may produce more read errors when pushed at full speed. A slower setting may complete with fewer errors. The examiner records the setting and any read errors rather than assuming that speed is always better.

### 2.3 EWF output details

When E01 is selected, Guymager writes the Expert Witness Format. [[E01-Expert-Witness-Format]] describes the container: a header, metadata, block descriptors, compressed data blocks, an optional error section, and a done section with a stored hash. Segmentation is controlled by the examiner. A large acquisition becomes `.E01`, `.E02`, and further segments. All segments belong to one logical image. A missing segment makes the set incomplete.

The examiner should record every segment name and hash each segment file as well as the logical image. A stored hash inside the E01 file is convenient, but it sits in the same container as the data. An independent manifest created at acquisition is stronger evidence.

### 2.4 RAW and AFF output

A RAW or dd image has no container overhead. Its hash is the hash of the whole file, which equals the hash of the source bytes when acquisition succeeded. This simplicity is useful for memory images, for tools that expect a flat file, and for long-term archives where container support may be uncertain.

The manual states AFF support. Because the exact variant is not specified there, an examiner who needs AFF4 should validate the output with the intended reader, such as [[AFF-and-AFF4-Concepts]] tooling, before relying on it. Do not convert a container format during examination of original evidence. Convert a verified working copy and record the conversion.

### 2.5 The acquisition information file

The manual calls the extended acquisition information file a main strength. Such a file typically records the source device, its reported size, case details entered in the GUI, the tool version, the hash values, and any read errors. This paragraph describes the expected categories, not a verified field list. The exact keys depend on the installed version. An examiner should open the file after acquisition and confirm what it actually contains.

The information file is a record, not proof. A case name typed into a dialog is self-reported. A hash in an information file is derived by the tool. Both should agree with the chain-of-custody record. A disagreement is a lead to investigate, not proof of tampering. Common causes include a typo, a wrong device selection, and a mismatch between the source and the destination.

### 2.6 Log and configuration handling

The manual gives two startup options. By default, Guymager writes to `/var/log/guymager.log`. The option `log=<log_file>` changes that path. The default configuration file is `/etc/guymager/guymager.cfg`. The option `cfg=<configuration_file>` selects another file, and passing `cfg=template.cfg` creates a template. Configuration options may also be given on the command line. When the same option appears in both places, the command line dominates.

Exit codes are documented. Exit code 0 is normal. Exit code 1 means AutoExit became active. Other exit codes relate to internal Guymager or Qt errors. An examiner automating acquisition should capture the exit code and the log together.

### 2.7 Command examples with explanation

The following commands are taken from the manual page examples. They do not acquire an image by themselves except through the GUI that opens. The purpose of each is to control logging or configuration.

```bash
# Write all log entries to ./my.log instead of the default path.
guymager log=my.log

# Create a template configuration file in the current directory.
guymager cfg=template.cfg

# Read configuration from my.cfg and use four compression threads.
guymager cfg=my.cfg CompressionThreads=4
```

Purpose. The first form redirects the audit trail to a working directory. The second creates a starting point for a repeatable configuration. The third sets a named option on the command line.

Privileges. The manual states that Guymager should run with root privileges because physical devices are normally inaccessible to ordinary users. Use an authorized lab machine and record who started the process.

Expected output. Normally the application window opens. Log text goes to the selected file. No acquisition result is printed to the terminal. The exit code is available after the application closes.

Interpretation. A non-zero exit code is a prompt to read the log. It does not by itself describe a failed acquisition. The image and the hash record must be inspected.

Limitations. These examples do not replace a written acquisition procedure. A configuration file can be edited by anyone with access, so its origin must be recorded.

### 2.8 Installation

On a Debian-based system, the package is installed from the distribution repository. The command below is a typical example, not a verified instruction for every release.

```bash
sudo apt-get update
sudo apt-get install guymager
guymager --version
```

Explanation. The first command refreshes package lists. The second installs the imager. The third attempts to print the version; some graphical programs may not implement that flag, so the reliable source of version information is the package metadata or the application's about dialog. Record the exact version in the acquisition log.

> [!note]+ Installation verification
>
> The package name is verified by the existence of the Debian manual page. The exact command output and the availability of a version flag are not verified and may differ by release.

---

## 3. Forensic Analysis: Observations, Artifacts, and Supported Conclusions

### 3.1 Separating observation from interpretation

An acquisition record contains observations and interpretations. An observation is a value the tool reported. An interpretation is a claim about what that value means. The examiner keeps the two separate in the report.

> [!note]+ Observation and interpretation
>
> Observation: Guymager reported SHA-256 value X for the source and the decoded image. Interpretation: the decoded bytes match the bytes read during acquisition. Unsupported conclusion: the source device was never modified before acquisition. That requires external records.

### 3.2 Observable evidence after acquisition

The examiner can observe the image file, its segments, its sizes, the stored hashes, the acquisition information file, the log, and any read-error record. Each has a source. The source of a hash is the tool's hash thread. The source of a device size is the operating system's device interface. The source of case metadata is the person who filled the dialog.

### 3.3 Supported conclusions

A matching hash supports integrity of the bytes between acquisition and verification. Per-block checks in E01 support localization of corruption to a sector range. An error section supports a statement that the tool could not read certain sectors at that time. A log with timestamps supports a statement about when the process ran, subject to system clock accuracy. [[Timezones]] and [[Clock-Synchronization]] explain why recorded times are not absolute truth.

### 3.4 Unsupported conclusions

A hash match does not prove that the correct device was selected. It does not prove that a write blocker was present. It does not prove that hidden areas such as a host protected area were included. It does not prove authenticity. A metadata field does not prove who typed it. A read error does not prove deliberate concealment.

### 3.5 Alternative explanations

A hash mismatch can result from storage decay, a partial copy, a wrong destination path, a changed configuration, or a genuine alteration. The examiner lists alternatives before drawing a conclusion. A read error can result from a damaged sector, a loose connection, a device that changed capacity reporting, or an unsupported command. The log and the error section narrow the possibilities but rarely eliminate them all.

### 3.6 Correlation with other records

The acquisition record should agree with the evidence identifier assigned during identification, the transfer log, and the storage record. [[Evidence-Identification-CoC]] and [[Evidence-Transfer]] describe those records. Disagreement is common and usually administrative. The examiner records the disagreement and states which record is treated as authoritative for which claim.

---

## 4. Practical Implementation: An Authorized Lab Workflow

### 4.1 Objective and environment

The goal is to acquire an image of a disposable lab disk, record integrity data, and verify the result. Use a Linux laboratory machine, a source disk with no valuable data, and a separate destination disk with enough free space. Use a hardware write blocker if the source is not disposable. Do not work on a production system.

### 4.2 Prerequisites

Guymager installed, root access, a known source device name, a destination path, and a written authorization note. The examiner records the device identifier from the operating system before starting. Device names can change between boots, so the identifier must include a serial number or a stable path where available.

### 4.3 Procedure

1. Record the evidence identifier, the collector, the date, the time, the timezone, and the authorization reference.
2. Connect the source through the write blocker. Confirm that the operating system sees the expected device.
3. Create a destination directory on a separate disk. Never place the image on the source.
4. Start Guymager with the chosen log path.
5. Select the source device and confirm its size and model against the record.
6. Choose the output format, compression, segmentation, and case metadata.
7. Start acquisition and wait for completion. Do not interrupt the process.
8. Save the acquisition information file and the log to the case record.
9. Hash the image or segments with an independent tool and write a manifest.
10. Verify the E01 set with `ewfverify` if EWF was selected.
11. Shut down and store the original evidence according to the local procedure.

### 4.4 Inspecting the source read-only

```bash
# List block devices with size and model. Read-only operation.
lsblk -o NAME,SIZE,MODEL,SERIAL,MOUNTPOINT

# Show kernel messages for the most recently attached device.
dmesg | tail -n 20

# Record the identifier and size into the case notes.
```

Explanation. `lsblk` reads device information from the operating system. `dmesg` shows recent kernel messages, which help confirm which device was attached. Neither command writes to the device. If a mount point appears for the source, unmount it before acquisition and record that action.

### 4.5 Independent hashing and manifest

```python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

image = Path("/case/output/image.E01")
record = {
    "evidence_id": "LAB-DISK-001",
    "file": image.name,
    "size_bytes": image.stat().st_size,
    "sha256": sha256_file(image),
    "tool": "guymager",
    "validation": "NOT_TESTED",
}
print(json.dumps(record, indent=2))
```

Objective. Produce a small, readable integrity record using only the Python standard library.

Dependencies and installation. Python 3. No third-party packages. Create the output directory before running.

Structure. `sha256_file` opens the image in binary read mode and updates the digest in one-megabyte chunks. The record is a dictionary with identifier, file name, size, hash, tool name, and validation label. The script prints JSON to standard output. Redirect it to a file in the case directory when satisfied.

Execution. Run with `python3 manifest.py`. Expected output is a JSON object with the computed values. Interpretation: the hash describes the E01 file itself, not the decoded evidence. For a decoded-image hash, use `ewfverify` as described in [[ewf-tools]].

Error handling. A missing file raises `FileNotFoundError`. A permission error means the case directory is not readable by the current user. Neither should be worked around by changing evidence permissions from the original.

Evidence-integrity implications. This script reads the image only. It creates no file until the output is redirected. The validation label stays `NOT_TESTED` until the procedure is executed in the lab.

Limitations. The script hashes one file. For segmented E01, enumerate all segments or rely on the tool that reads the set as one logical image. Do not present a segment hash as the evidence hash.

### 4.6 Expected output, illustrative

The following text is illustrative. It was not captured during writing.

```text
Guymager started with log=my.log
Device: /dev/sdX  MODEL=Example Disk  SIZE=500 GB
Output: EWF  image.E01  compression=on
Hash: MD5  ...  SHA256  ...
Acquisition finished. Exit code 0.
```

Interpretation. The lines represent categories an examiner expects to see. Actual wording depends on the version. A report must quote the real log, not this illustration.

### 4.7 Common errors

| Symptom | Likely cause | Response |
|---|---|---|
| Permission denied on device | Process lacks root privileges | Run as root in the lab and record the operator |
| Source device appears as a mount point | Operating system mounted the source | Unmount read-only, record the action, recheck |
| Non-zero exit code | AutoExit or internal error | Read the log before drawing any conclusion |
| Read errors in information file | Damaged sectors or unstable connection | Record sector ranges, consider a slower reacquisition |
| Destination out of space | Insufficient free space or compression off | Use a larger destination; do not delete partial images |

---

## 5. Advanced: Automation, Scale, and Limits

### 5.1 Repeatable configuration

A configuration file supports consistent acquisitions across many machines. Create the template, set the options that the site requires, and keep the file under version control. Start Guymager with `cfg=<file>` and record the file hash with the case record. Command-line options dominate file options, so log the full command line as well.

Automation must not remove human checks. Device selection is the highest-risk step. A script that picks the first disk can image the wrong device. Keep device confirmation explicit even in a semi-automated workflow.

### 5.2 Large-scale acquisition

For many disks, plan storage before starting. A compressed E01 of a mostly empty disk can be far smaller than the source, while an encrypted or already-compressed disk barely shrinks. Estimate the worst case as raw capacity. Segmented output simplifies transfer to archive media, but every segment must be recorded and verified. A missing segment is a broken image.

Throughput depends on the source, the write blocker, the destination disk, and the compression thread count. A fast imager can expose unreliable hardware. Monitor the log for read errors instead of treating speed as a quality measure.

### 5.3 Cross-source correlation

The acquisition record becomes useful when compared with other sources. Network capture timestamps, [[DNS-Logs]], endpoint process creation records, and file system timelines can be placed on a common clock. The acquisition time itself is an anchor, not a statement about when data was created. [[Event-Correlation]] covers the method. Always state the timezone and clock source.

### 5.4 Encrypted and damaged storage

If the source is encrypted, the image contains ciphertext. Guymager copies bytes; it does not decrypt. [[Full-Disk-Encryption]] explains why analysis may be limited. If the source is a solid-state drive, TRIM and wear leveling may have removed data before acquisition. [[SSD-TRIM]] and [[Wear-Leveling]] describe those limits. An image cannot recover bytes the device no longer exposes.

Hidden areas such as a host protected area or device configuration overlay may not be included in the logical block address range that the operating system reports. An examiner should not claim that an image covers every physical byte of a drive unless the method is validated for that claim.

### 5.5 Anti-forensic indicators

A log that shows device size different from the label, a large number of read errors, or an unexpected partition table may indicate tampering, hardware failure, or a mismatch in device selection. These are leads, not conclusions. The examiner documents alternatives and seeks independent evidence. [[Anti-Forensic-Concepts]] collects common indicators.

### 5.6 Validation and tool confidence

Before casework, validate the installed Guymager version on a disposable disk with known content. Compare the decoded image hash with an independent raw copy. Repeat after any version or configuration change. Record the validation result. A tool's reputation is not a substitute for local validation.

### 5.7 Limitations summary

- No write blocking. External hardware or a disposable source is required.
- Root privileges are needed, which increases the consequence of a device selection error.
- The official project site was not reachable during research, so current upstream status and license are unverified here.
- AFF4 support is not confirmed by the manual wording that says AFF.
- A graphical workflow is harder to automate than a command-line imager.
- Hashes support integrity, not authenticity or correct collection.
- Analysis of the image requires separate tools.

> [!important]+ Reporting rule
>
> Name the tool, version, source identifier, destination path, format, hash algorithms, hash values, write-blocking method, and verification result in the acquisition report. State uncertainty explicitly. Do not convert a tool observation into a claim about a person's actions.

---

## References

- [guymager(1) manual page](https://manpages.debian.org/testing/guymager/guymager.1.en.html) — Debian Manpages. Package version 0.8.13-3, page dated 2026-02-28. Accessed 2026-11-27.
- [Debian package tracker: guymager](https://tracker.debian.org/pkg/guymager) — Debian. Accessed 2026-11-27.
- [Guymager official site](https://guymager.com/) — Guy Voncken. Site not reachable during research; status unverified. Accessed 2026-11-27.
- [libewf repository](https://github.com/libyal/libewf) — Joachim Metz and contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE 17-F-002-2.1 Best Practices for Computer Forensic Acquisitions](https://www.nist.gov/osac/standards-library/swgde-17-f-002-21) — SWGDE, OSAC Registry. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and contributors. Accessed 2026-11-27.
