---
title: Write Blockers
aliases:
  - Write Blocking
  - Forensic Write Protection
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

# Write Blockers

A write blocker is a device or mechanism that allows read access to storage while preventing write access. Write blockers protect original evidence from accidental modification during acquisition.

> [!info]+ Key idea
>
> A write blocker is a control, not a guarantee. Use it, verify that it works, and still never connect original evidence to a system you do not trust.

The rule behind write blockers is simple: preserve the original and examine a copy. See [[Original-vs-Forensic-Image-vs-Working-Copy]]. Write blockers support that rule but do not replace careful handling.

```mermaid
flowchart TD
  ORIG["Original evidence device"] --> BLK["Write blocker"]
  BLK --> READ["Read commands pass"]
  BLK --> WRITE["Write commands blocked"]
  BLK --> HOST["Acquisition computer"]
  HOST --> IMG["Forensic image"]
```

The diagram shows the blocker between the original device and the acquisition computer. Reads pass through; writes are stopped before they reach the evidence.

---

## Fundamentals

### Why write blocking matters

When a storage device is connected to a computer, the operating system may automatically write to it. Examples include:

- Mounting a file system can update journal or metadata areas.
- Operating systems may write a volume label or mount point.
- Automatic scans may create hidden files.
- A damaged file system may trigger a repair operation.

Any of these changes the original evidence. A write blocker sits between the evidence device and the examiner's computer so that read commands pass but write commands are rejected.

### The two broad types

Write blockers come in two families:

- Hardware write blockers are physical devices inserted between the evidence drive and the acquisition computer. See [[Hardware-Write-Blockers]].
- Software write blockers are settings or programs on the acquisition computer that prevent writes. See [[Software-Write-Blockers]].

Hardware blockers are generally stronger because they operate below the operating system. Software blockers are cheaper and useful when hardware is unavailable, but they depend on the operating system behaving correctly.

### Where write blockers are used

Write blockers are used during:

- Dead acquisition of a hard disk drive (HDD) or solid-state drive (SSD).
- Acquisition of removable media such as Universal Serial Bus (USB) drives and memory cards.
- Access to an evidence image through a read-only interface.
- Verification reads of original media.

They are not used for live acquisition of a running system, because blocking writes would interfere with normal operation. See [[Live-vs-Dead-Acquisition]].

### What a write blocker does not do

A write blocker does not:

- Make a copy by itself.
- Verify that the copy is correct.
- Protect against physical damage.
- Prevent the operating system from changing its own state.
- Prove that no earlier change occurred.

The examiner still needs imaging and verification. See [[Forensic-Disk-Imaging]] and [[Forensic-Acquisition-Verification]].

---

## Technical internals

### Where blocking happens

Storage commands travel from the operating system through a host bus adapter and a drive interface such as Serial Advanced Technology Attachment (SATA), Small Computer System Interface (SCSI), or Non-Volatile Memory Express (NVMe). A hardware write blocker sits in this path. It inspects commands and allows read operations while returning an error or ignoring write operations.

Common interfaces that blockers support include:

- Integrated Drive Electronics (IDE) and SATA.
- SCSI and Serial Attached SCSI (SAS).
- USB.
- Peripheral Component Interconnect Express (PCIe) and NVMe.
- Secure Digital (SD) cards.

### Read-only modes

Blockers may implement read-only behavior in several ways:

- Firmware in the blocker rejects write commands.
- A physical switch selects a read-only mode.
- The blocker presents the device as read-only to the host.
- Software mounts a file system with read-only flags.

Record the mode used. A device that presents itself as read-only through a software flag is weaker than one that rejects commands in hardware.

### Validation of a blocker

A blocker should be tested before and after case work:

1. Connect a disposable test drive with a known hash.
2. Attempt to write to it through the blocker.
3. Confirm the write fails.
4. Re-hash the drive and confirm the hash is unchanged.

This is a known-answer test. Record the result. [[Hardware-Write-Blockers]] and [[Software-Write-Blockers]] give more detail per type.

### Interaction with encryption and TRIM

Encrypted drives and SSDs need care. Some hardware blockers may issue commands that a self-encrypting drive interprets in unexpected ways. TRIM (a command that tells an SSD which blocks are no longer in use) can erase data. A blocker must prevent TRIM and other destructive commands, not just obvious writes. Verify this behavior. See [[SSD-TRIM]] and [[Full-Disk-Encryption]].

---

## Forensic analysis

### Observable evidence

Observable evidence includes the blocker model, its firmware version, the mode selected, the test result, and the hashes before and after acquisition. These facts show whether protection was in place.

### Artifacts from blocking

A blocker may change nothing on the evidence device. It may, however, appear as a new device in the acquisition computer's logs. Record that the acquisition host saw the blocker, because later analysis of the host should not confuse it with the evidence device.

### Supported and unsupported conclusions

From a validated blocker and matching hashes, the examiner can state that the acquisition process did not modify the original device. The examiner cannot claim the device was never modified before acquisition. Write blocking addresses the collection step only.

### Alternative explanations

A hash mismatch after acquisition may mean the blocker failed, the drive was already changing, or the hash tool was misused. A failed write test may mean the test drive was faulty rather than the blocker being defective. Investigate before assigning cause.

### Reliability and correlation

Reliability comes from documented validation and matching hashes. Correlate the acquisition log with the chain of custody record. [[Evidence-Collection-Documentation]] explains what to record.

---

## Practical implementation

The following commands are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Testing that a device path is read-only (Linux)

```bash
# Check the kernel-reported read-only flag for a block device.
cat /sys/class/block/sdb/ro
```

Purpose: read the kernel's read-only flag for a device. Installation: a Linux system with sysfs. Syntax: the path names the device. Expected output: `1` means read-only, `0` means writable. Interpretation: a `1` supports the claim that the kernel sees the device as read-only. Errors: "no such file" means the device name is wrong. Limitation: this reflects the kernel's view, not the blocker's internal behavior. Forensic relevance: record the output alongside the blocker model.

### Attempting a controlled write test on a disposable device

```bash
# Attempt a harmless write to a test device through the blocker; failure is expected.
dd if=/dev/zero of=/dev/sdb bs=512 count=1 2>&1
```

Purpose: confirm writes are blocked. Installation: GNU `dd`. Privileges: elevated rights are normally required. Expected output: an error such as "read-only file system" or "operation not permitted". Interpretation: failure confirms blocking. Errors: if the write succeeds, stop immediately; the test device must be disposable. Limitation: this test changes nothing only when the blocker works. Forensic relevance: perform this on a test drive, never on evidence.

### Verifying a hash is unchanged

```bash
# Re-hash a test device after the write attempt.
sha256sum /dev/sdb
```

Purpose: confirm the device content did not change. Expected output: a hexadecimal hash matching the earlier value. Interpretation: a match supports integrity. Limitation: hashing a whole device reads every block and takes time.

---

## Advanced

### Building a validation record

A structured validation record supports repeatability:

```yaml
blocker_model: "illustrative hardware write blocker"
firmware_version: "illustrative"
interface: "SATA"
mode: "read-only"
test_device: "disposable test drive"
write_attempt_result: "rejected"
hash_before: "illustrative-placeholder"
hash_after: "illustrative-placeholder"
validation_utc: "illustrative"
operator: "lab operator"
```

Never fabricate hash values. Use real measured values in a real case.

### Automation of validation logs

A script can store validation results for many blockers and compare hashes.

```python
"""
Objective: compare two hashes for a write-blocker validation test.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
def compare(before: str, after: str) -> str:
    return "PASS" if before.strip().lower() == after.strip().lower() else "FAIL"

print(compare("placeholder-a", "placeholder-a"))
```

Structure: `compare` normalizes case and whitespace. Limitations: this compares strings only; it does not measure devices.

### Anti-forensic considerations

An adversary cannot easily defeat a hardware blocker, but collection can still fail if the blocker is misconfigured. A write blocker that forwards TRIM or security commands may damage SSD evidence. Verify command handling for the specific drive and blocker pair.

### Large-scale and cloud contexts

Write blockers apply to physical media. In cloud and remote collection there is no device to block. The equivalent control is using read-only interfaces and supported export APIs. See [[Cloud-Evidence-Collection]] and [[Remote-Evidence-Collection]].

---

## Summary

Write blockers prevent writes during acquisition. Prefer hardware blockers, validate them with a disposable test device, and still verify hashes. A blocker protects the original; it does not replace imaging, verification, or documentation.

## Selecting, Testing, and Using a Write Blocker

A write blocker is only as good as its configuration and validation. This section gives a practical selection and test process.

### Assessing the need

Start with the evidence type. A physical disk that will be imaged through a dead acquisition needs a blocker. A network capture file does not. A cloud export does not have a device to block. A live system cannot be blocked without disrupting normal operation. Match the control to the method. If the device interface is unusual, check compatibility before the case begins. An unverified adapter is a risk, not a solution.

### Building a validation record

Validation answers one question: can this configuration write to the evidence device? Test with a disposable drive that has no case data. Record the blocker model, serial number, firmware, interface, adapter, and drive type. Hash the test drive. Attempt a harmless write through the blocker. The write must fail. Hash the drive again and compare. Record the result as a pass or fail for that exact configuration. Repeat for every combination used in case work. A result for one interface does not carry over to another.

### Operational checklist

Before connecting evidence, confirm that the blocker is powered, the correct mode is selected, and the test record is current. Connect the evidence device to the blocker, not directly to the computer. Verify that the operating system sees the device as read-only where it reports such a flag. Hash the source through the blocker. Acquire the image. Re-hash the source after acquisition. A change in the source hash means stop and investigate. See [[Forensic-Acquisition-Verification]].

### Common failures

Failures include a blocker in write-enabled mode, an adapter that bypasses the blocker, firmware that forwards destructive commands, and an operating system that mounts writable despite the flag. A drive with bad sectors may return read errors that look like a blocker problem. A missing validation record is itself a failure of process, even if the device worked. Treat an untested configuration as untrustworthy.

### Worked example

A lab receives a Serial Advanced Technology Attachment (SATA) test disk. The examiner selects a hardware blocker that lists SATA support. A disposable test disk is connected. The write attempt returns an error and the hash is unchanged; that configuration is marked pass. The evidence disk is then connected through the same blocker and port. The kernel reports the device as read-only. The examiner hashes the source, images it, and hashes the source again. Both source hashes match. The image hash matches the source. The record states the blocker model, firmware, mode, validation result, and all hashes. The examiner then analyzes a working copy, never the image of record.

### Limits of the control

A write blocker protects the collection step only. It does not restore earlier changes, prove authenticity, or verify that the correct device was selected. A matching hash supports integrity but not correctness of collection. The examiner must still record identifiers and tool versions. See [[Acquisition-Errors]] for mistakes a blocker cannot prevent.

## Key Terms and Guided Review

### Glossary

Bitstream image is a copy that includes every sector of a device, including unallocated space. It is the usual goal of dead acquisition.

Blocker firmware is the software inside a hardware blocker that decides which commands pass. Its version is part of the validation record.

Bridge is an adapter that converts one storage interface to another. A bridge without read-only firmware does not protect evidence.

Command filtering is the blocker's examination of storage requests. Read commands pass; write and destructive commands are rejected.

Destructive command is an instruction such as TRIM, secure erase, or sanitize. A blocker must stop these, not just ordinary writes.

Host bus adapter is the hardware that connects a computer to a storage device. The blocker sits between this adapter and the evidence device.

Known-answer test is a validation method using data with a known expected result. The tool or blocker is tested against that known result before case work.

Mount is the operating system operation that makes a file system accessible. A mount can write metadata, which is why write protection is needed.

Read-only flag is a setting reported by an operating system. It is evidence of the system's view, not proof of hardware enforcement.

Read-only mode is a blocker configuration that rejects writes. Record the selected mode before connecting evidence.

Self-encrypting drive is a storage device that encrypts data internally. Management commands may be needed to unlock it, and a blocker may block those commands.

Serial Advanced Technology Attachment (SATA) is a common drive interface. Serial Attached SCSI (SAS) and Non-Volatile Memory Express (NVMe) are others. Compatibility must be checked per interface.

Test media is a disposable device used for validation. It must never be case evidence.

Validation record is the written result of a write test, including model, firmware, interface, adapter, drive type, result, and hashes.

Working copy is a duplicate used for analysis. Write blockers protect originals, not working copies.

### Guided review questions

Question one: what does a write blocker protect? Guidance: the original evidence during the collection step. It does not restore earlier changes or prove authenticity.

Question two: why is hardware usually stronger than software blocking? Guidance: hardware acts below the operating system, so an operating system bug or automatic repair cannot bypass it.

Question three: why test destructive commands and not just writes? Guidance: commands such as TRIM can discard data on solid-state drives without a conventional write.

Question four: what should happen when a write test succeeds? Guidance: stop using that configuration on evidence, investigate the cause, and validate again.

Question five: why is a matching hash still necessary with a blocker? Guidance: the hash detects change even if the blocker behaved unexpectedly. The two controls are complementary.

Question six: can a validation result be reused for another interface? Guidance: no. Each blocker, firmware, adapter, and drive combination needs its own test.

Question seven: why record the blocker model and firmware? Guidance: so another examiner knows exactly which configuration was validated and can reproduce or challenge it.

## Detailed Write Blocker Validation and Use Procedure

The procedure below turns the general rule into a repeatable laboratory activity. It uses a disposable test drive and a single blocker configuration.

1. Identify the evidence type and decide whether a write blocker is needed. Physical media collected while powered off needs one. A live system, a network capture file, and a cloud export do not. Record the decision and its reason.

2. Select a blocker that lists support for the exact drive interface. Check the firmware version and any physical mode switch. If the documentation does not mention the interface, treat the combination as untested.

3. Choose a disposable test drive. It must contain no case data and no personal information. Label it clearly as a test device so it never enters evidence storage.

4. Hash the test drive through the blocker. Record the algorithm, value, tool name, version, and the device path used. This hash is the baseline for the write test.

5. Verify the blocker's mode. If the blocker reports a read-only state, record it. If it does not, rely on the write test result instead.

6. Attempt a harmless write to the test drive through the blocker. Use a single block of zeros. The attempt must fail. Record the exact error message.

7. Hash the test drive again and compare with the baseline. A match confirms that this configuration prevented the write. A difference means the blocker failed or was bypassed; stop and investigate.

8. Test destructive commands for solid-state media. If the drive is solid-state, confirm that TRIM and similar commands cannot pass. An ordinary write test is not enough for such media.

9. Record a validation result for this exact combination of blocker, firmware, adapter, and drive type. Mark other combinations as not tested. Build a matrix over time.

10. Connect the evidence device to the validated blocker and port. Do not connect it directly to the acquisition computer. Verify that the operating system sees a device and record its reported identifier.

11. Compare the evidence device's serial number with the evidence label. A blocker does not protect against selecting the wrong device. This check is separate from write protection.

12. Hash the source through the blocker. Record the value. A read error indicates a possible failing drive or connection problem; record it and assess whether acquisition can proceed.

13. Acquire the image with a documented tool and version. Record the tool settings, including block size and error handling options. Save any error output to a log in the working directory.

14. Hash the source again after acquisition. Compare with the earlier source hash. A change means stop; the evidence may have been modified despite the blocker.

15. Hash the image and compare with the source hash. For a raw image the values should match. For other formats follow the tool's documented verification method and record it.

16. Store the image read-only and create a working copy. Verify the working copy hash before analysis. Never run tools on the image of record.

17. Write the collection record with blocker model, serial, firmware, mode, validation result, device identifiers, tool versions, all hashes, and UTC times. See [[Evidence-Collection-Documentation]].

18. Review the record with a second person. Ask whether every claim is supported by a recorded value. A claim that the blocker worked without a validation record is not supported.

The procedure is longer than the concept it protects, and that is appropriate. Write protection is a control that must be demonstrated, not assumed. A blocker that has not been tested is a piece of hardware with a label, not evidence protection.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI Guidelines on Best Practice for Forensic Science Providers](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/doku.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
