---
title: Software Write Blockers
aliases:
  - Software Write Protection
  - Read-Only Mounting
tags:
  - digital-forensics
  - evidence-collection
  - write-protection
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Software Write Blockers

A software write blocker is a setting or program on an acquisition computer that prevents writes to a storage device. It is a cheaper and more flexible alternative to a hardware blocker, but it depends on the operating system and application behaving correctly.

> [!info]+ Key idea
>
> Software blocking is useful when hardware is unavailable, but it is weaker. Verify the setting, test with a disposable device, and prefer a hardware blocker when the evidence matters most.

Software blockers are one family of [[Write-Blockers]]. Compare them with [[Hardware-Write-Blockers]].

```mermaid
flowchart TD
  DEV["Block device"] --> FLAG["Kernel read-only flag"]
  FLAG --> MOUNT["Read-only mount with norecovery"]
  MOUNT --> APP["Application read-only mode"]
  APP --> TEST["Write test on disposable media"]
```

The diagram shows stacked software controls. Each layer depends on the one below it, so the final write test checks the whole chain.

---

## Fundamentals

### What software can block

Software write protection can act at several levels:

- The kernel can mark a block device read-only.
- A file system can be mounted with read-only flags.
- An imaging application can open a device with read-only access.
- An operating system feature can prevent automatic mounting or automatic repair.

Each level is a different strength. A kernel-level read-only flag is stronger than an application promise not to write.

### Common situations

Software blocks are used when:

- No hardware blocker supports the drive interface.
- A field examiner needs a quick, portable control.
- An image file must be examined without altering it.
- A virtual machine disk must be accessed read-only.

### Why software is weaker

A software blocker runs on the same computer that reads the evidence. If the operating system has a bug, a driver ignores a flag, or an application writes despite the setting, the original evidence can change. Automatic file system repair is a common risk. A hardware blocker stops these problems below the operating system. See [[Hardware-Write-Blockers]].

### Rule of use

Treat software blocking as a convenience, not a guarantee. Always:

1. Verify the read-only setting with a command.
2. Test with a disposable device.
3. Hash the evidence before and after.
4. Record the exact method and version.

---

## Technical internals

### Linux read-only mounts

Linux can mount a file system read-only with the `ro` option. The kernel then rejects write operations through that mount. Important options include:

- `ro` mounts read-only.
- `norecovery` prevents a journal replay on mount, which would write to the file system.
- `noauto` prevents automatic mounting at boot.

Mounting without `norecovery` can modify a journal even when `ro` is set. That is why examiners often mount images with both `ro` and `norecovery`. For file-system detail see the file system analysis domain notes by path text.

### Linux block-level read-only

A block device can be marked read-only at the kernel level with a blockdev command. This acts below any file system mount. Record the command and verify the flag afterward. A read-only block device flag is stronger than a mount flag because it applies to the whole device.

### Windows write protection

Windows does not offer a universal read-only flag for a physical disk equivalent to the Linux block device flag. Common approaches include:

- Using an imaging tool that opens the disk with read-only access.
- Avoiding automatic mounting through disk management settings.
- Using a hardware blocker where possible.

Windows may write to a disk during mounting, such as updating a volume label or mounting a volume. Software-only protection on Windows is therefore weaker. Record the tool name and version.

### Imaging application controls

Forensic imaging tools often include a "read-only" mode. These tools open the source device with restricted access. Verify the tool's documentation and version. A tool that claims read-only access still relies on the operating system's device driver.

### Image files as evidence

An evidence image is a file. It can be opened read-only with software. Mounting an image read-only protects the image, but the image itself is already a copy. The original evidence device should still be handled with a blocker. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

---

## Forensic analysis

### Observable evidence

Observable evidence includes the commands used, the reported read-only flags, the tool name and version, and hashes before and after. These facts support the claim that software protection was applied.

### Artifacts from software blocking

Software blocking does not write to the evidence device when it works. It does affect the acquisition host: kernel logs may record mount attempts, and the device may appear in system logs. Record this so host artifacts are not confused with evidence.

### Supported and unsupported conclusions

With verified flags and matching hashes, the examiner can state that the software method prevented writes during acquisition. The examiner cannot claim hardware-level protection or guarantee that an untested driver did not write. State the method honestly.

### Alternative explanations

A hash mismatch may come from journal replay, a driver that ignored the flag, or a failing device. A read-only flag that reads as writable may mean the command targeted the wrong device. Investigate before concluding.

### Reliability and correlation

Reliability depends on verification and documentation. Correlate the software method record with the imaging log and hash. [[Forensic-Acquisition-Verification]] covers verification.

---

## Practical implementation

The following commands are illustrative and were not executed. Validation status: `NOT_TESTED`. Use only on disposable test media or evidence images.

### Mounting an image read-only on Linux

```bash
# Create a mount point and mount an evidence image read-only without journal recovery.
sudo mkdir -p /mnt/evidence-ro
sudo mount -o ro,norecovery,loop /evidence/image.raw /mnt/evidence-ro
```

Purpose: access file-system contents without writing. Installation: standard Linux mount utilities. Syntax: `-o` sets options; `ro` prevents writes; `norecovery` avoids journal replay; `loop` uses the file as a loop device. Privileges: `sudo` is needed. Expected output: no output on success. Interpretation: check the mount options to confirm read-only status. Errors: "wrong fs type" indicates an unsupported file system. Limitation: this protects the image, not the original device. Forensic relevance: analyze a working copy, not the mounted image of record.

### Verifying mount options

```bash
# Confirm the mount is read-only.
findmnt -T /mnt/evidence-ro -o TARGET,OPTIONS
```

Purpose: verify the applied options. Installation: `util-linux`. Expected output: a line listing options including `ro`. Interpretation: presence of `ro` supports the claim. Limitation: this reflects the kernel's view of the mount.

### Setting a block device read-only

```bash
# Mark a test block device read-only at the kernel level.
sudo blockdev --setro /dev/sdb

# Read back the state; 1 means read-only.
blockdev --getro /dev/sdb
```

Purpose: apply and verify block-level protection. Installation: `util-linux`. Privileges: elevated rights. Expected output: `1` after the command. Interpretation: a `1` confirms the kernel flag. Errors: "invalid device" means the path is wrong. Limitation: this is a kernel flag, not hardware enforcement. Forensic relevance: use on a disposable test device when validating a method.

### Controlled write test

```bash
# Attempt a write to the read-only test device; failure is expected.
dd if=/dev/zero of=/dev/sdb bs=512 count=1 2>&1
```

Purpose: validate that writes fail. Expected output: an error such as "read-only file system". Interpretation: failure confirms the setting for this configuration. Limitation: use only disposable media.

### Software method record excerpt

```yaml
method: "Linux blockdev --setro plus mount -o ro,norecovery"
kernel_flag_checked: true
mount_options_checked: true
write_test_result: "rejected"
hash_before: "illustrative-placeholder"
hash_after: "illustrative-placeholder"
tool_versions: "illustrative"
validation_utc: "illustrative"
```

---

## Advanced

### Automating protection checks

```python
"""
Objective: parse a saved findmnt output and flag a missing read-only option.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
from pathlib import Path

text = Path("/work/mount-options.txt").read_text(encoding="utf-8")
if "ro" in text.split(","):
    print("PASS: read-only option present")
else:
    print("CHECK: read-only option not found")
```

Structure: the script reads saved command output and checks for `ro`. Limitations: a text check cannot replace a live verification. Use it as a reminder, not proof.

### When hardware is unavailable

If no hardware blocker fits the interface, use the strongest software method available, test it, and record the limitation. Consider whether the case requires the evidence at all. If the risk of modification is unacceptable, seek another source or a compatible hardware blocker.

### Journal and metadata risks

File systems may write metadata on mount. Always include `norecovery` when mounting a questionable image. See the file system analysis domain for journal details by path text. If a journal replay occurs, the image has changed; use a fresh copy.

### Anti-forensic indicators

A device that ignores a read-only flag or a tool that reports success despite errors is a warning. Stop and investigate. An adversary may have damaged the file system so that ordinary mounts trigger repair. Use a verified copy and document the condition.

### Cross-source correlation

Record the software method in the collection notes and link it to the hash record. [[Evidence-Collection-Documentation]] explains how. A missing method record weakens the acquisition even when hashes match.

---

## Summary

Software write blockers are convenient but weaker than hardware blockers. Verify kernel and mount flags, test with disposable media, and record the exact method and version. Prefer hardware protection whenever the evidence is important.

## Platform Practice and Validation Checklist

Software protection depends on the platform. This section gives practical detail for common systems and a repeatable validation checklist.

### Linux layers

Linux offers several layers. A block device can be marked read-only with `blockdev --setro`. A file system can be mounted with `ro` to stop writes and `norecovery` to stop journal replay. The loop device can expose an image file in read-only mode. Each layer is separate. A read-only mount does not make the underlying block device read-only, and a read-only block device does not by itself set mount options. Use both where the method matters, then verify each with a command. Record the commands and their output.

### Windows practice

Windows does not provide a simple universal read-only flag for a physical disk. Examiners rely on imaging tools that open the device with restricted access, on disabling automatic mounting where possible, and on hardware blockers where the interface allows it. Windows may write metadata during mounting, so a software-only method needs a careful write test on disposable media. Record the tool name, version, and the exact options used. Do not assume that a graphical tool's read-only checkbox was effective without validation.

### macOS consideration

macOS provides read-only mounting options through command-line mount flags in some configurations. Behavior varies by version and file system. Verify the exact flag and test it on disposable media before relying on it. Because behavior changes between releases, record the macOS version with the validation result.

### Journal replay and access times

A journaling file system may write during mount even when no user file is opened. The `norecovery` option prevents that replay for a mounted image. Access times may also change when files are read, depending on mount options. If access times matter to the case, record the mount options that controlled them. A change caused by the examiner is a contamination artifact and must be separated from original state. See [[Evidence-Contamination]].

### Validation checklist

Use the same checklist every time: identify the exact device path, apply the read-only setting, verify the setting with a query command, attempt a write on disposable media, hash before and after, and record the result with the tool version. Repeat after any change to the operating system or tool. A validation performed on one kernel version does not transfer to another.

### When to reject a software-only method

Reject a software-only method when the evidence is critical and a compatible hardware blocker exists, when the write test fails, when the operating system cannot report a read-only state, or when automatic repair cannot be disabled. In those cases, seek a hardware blocker or a supported export. State the reason in the record. A rejected method is a decision, not a failure of the case.

### Worked example

A lab mounts an evidence image read-only with `ro` and `norecovery`. The examiner verifies mount options with `findmnt`, attempts a write to a disposable test file through the same path, and confirms the attempt fails. The image hash is unchanged. The record lists the commands, kernel version, tool version, and validation result. Analysis then runs on a separate working copy. The examiner does not claim hardware-level protection, only that the software method was verified for this configuration.

## Key Terms and Guided Review

### Glossary

Access time is a file timestamp that may change when a file is read. Mount options can control whether it changes.

Block device is an operating system representation of a storage device as a stream of blocks. It can be marked read-only at kernel level.

File system mount is the operation that attaches a file system to a directory. Mount options decide whether writes are allowed.

Journal is a structure that records file system changes. A journal replay on mount can write metadata even when no user file is opened.

Kernel flag is a setting reported by the operating system kernel, such as the read-only state of a block device. It is a software control.

Loop device is a Linux feature that exposes a file as a block device. It can be created in read-only mode for image inspection.

Mount option `norecovery` prevents journal replay when an image is mounted. It reduces the chance of changing the image.

Mount option `ro` mounts a file system read-only. It is weaker than a block-level read-only flag because it applies to the mount, not the device.

Read-only protection is any method that prevents writes. Software protection depends on the operating system honoring the setting.

Software-only method is a collection approach that uses no hardware blocker. It needs careful validation before use.

Validation checklist is a fixed set of steps: identify device, apply setting, verify setting, test write on disposable media, hash before and after, record result.

Version history is a record of operating system and tool versions. A validation result does not transfer to a new version.

Windows imaging tool is a program that opens a disk with restricted access. Its read-only behavior must be documented and validated.

Working copy is a copy used for analysis. Software protection is most often applied to images and working copies rather than originals.

Write test is a controlled attempt to write to disposable media through the same settings used for evidence. Success means the method is unsafe.

### Guided review questions

Question one: why use both a block-level flag and a read-only mount? Guidance: they act at different layers. Using both reduces the chance that one layer is missed.

Question two: why is `norecovery` important? Guidance: a journal replay can write metadata to an image even when the mount is read-only.

Question three: why is Windows software-only protection weaker? Guidance: Windows may write metadata during mounting and lacks a simple universal read-only disk flag.

Question four: when should a software-only method be rejected? Guidance: when the write test fails, automatic repair cannot be disabled, or a compatible hardware blocker exists for critical evidence.

Question five: why record the exact commands? Guidance: so another examiner can see what protection was applied and reproduce the check.

Question six: what does a kernel read-only flag prove? Guidance: that the kernel reports the device as read-only. It does not prove hardware enforcement or absence of earlier change.

Question seven: why revalidate after an operating system upgrade? Guidance: driver and kernel behavior can change, so an earlier validation may no longer hold.

## Extended Software Validation Procedure

Software protection is easy to apply and easy to misapply. This procedure gives a routine that makes the result checkable.

1. Decide which layer will provide protection. Options include a kernel read-only flag on a block device, read-only mount options on a file system, a read-only mode in an imaging tool, and a read-only loop device for an image file. State the chosen layer and why.

2. Record the operating system version, kernel version, and tool versions before testing. A validation result is tied to these versions. A later upgrade requires a new test.

3. Identify the exact target. Use a persistent identifier such as a serial number rather than a device path alone. Device paths can change between boots.

4. Apply the read-only setting. For a Linux block device this may be a kernel flag; for a mount it may be the `ro` and `norecovery` options; for an image it may be a read-only loop device.

5. Verify the setting with a query command. For a block device, read the kernel's reported read-only state. For a mount, inspect the applied options. Record the command and its output.

6. Prepare disposable media through the same path. The media must not be case evidence.

7. Attempt a write through the protected path. The attempt must fail. Record the error message. If it succeeds, stop; the method is unsafe for this configuration.

8. Hash the disposable media before and after the write attempt. A match supports the conclusion that no change occurred. Record both values.

9. Check journal behavior. If the file system journals, confirm that the method prevents replay on mount. A read-only mount without `norecovery` may still write metadata. Record the options that were applied.

10. Check access-time behavior if timestamps matter. Some mounts update access times when files are read. Record the options that controlled this and note any change that the examination itself caused.

11. Document the result with all commands, outputs, versions, and hashes. Mark the method as validated for this configuration only.

12. Apply the same method to the evidence or image. Re-verify the setting after connection. Do not assume that a setting survived a device change.

13. Hash the source and acquire. Follow the acquisition tool's documented method and record its options.

14. Re-hash the source after acquisition. A change means stop and investigate. Software controls can fail silently.

15. Create a working copy and verify it before analysis. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

16. At review, ask whether the validation used the same operating system version, tool version, and settings as the case work. If not, the validation does not support the claim.

A software method can be perfectly adequate when it is validated and when the evidence value does not justify a hardware blocker. The weakness is not that software fails every time; it is that failure can be invisible. The write test makes it visible. The record makes it reviewable.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Linux mount(8) manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [Linux blockdev(8) manual page](https://man7.org/linux/man-pages/man8/blockdev.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/doku.php) — Brian Carrier and contributors. Accessed 2026-11-27.
