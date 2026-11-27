---
title: Hardware Write Blockers
aliases:
  - Hardware Write Blocking
  - Forensic Bridge Boards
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

# Hardware Write Blockers

A hardware write blocker is a physical device placed between an evidence storage device and an acquisition computer. It permits read commands and blocks or ignores commands that would change the evidence device.

> [!info]+ Key idea
>
> Hardware blockers work below the operating system, so they are stronger than software settings. Validate the exact blocker and interface pair before relying on it.

Hardware blockers are the preferred control for dead acquisition of physical media. See [[Write-Blockers]] for the general principle and [[Software-Write-Blockers]] for the alternative.

```mermaid
flowchart TD
  DRIVE["Evidence drive"] --> ADAPTER["Interface adapter"]
  ADAPTER --> BLOCKER["Hardware blocker firmware"]
  BLOCKER --> HOST["Acquisition host"]
  BLOCKER --> REJECT["Destructive commands rejected"]
```

The diagram places blocker firmware in the signal path. Every command must pass through it, which is why hardware protection is stronger than a host setting.

---

## Fundamentals

### Physical form factors

Hardware blockers appear in several forms:

- Bridge boards that convert one interface to another, such as Integrated Drive Electronics (IDE) to Universal Serial Bus (USB), with read-only firmware.
- Standalone desktop units with multiple ports for different drive types.
- Portable field units for on-site acquisition.
- Card readers with read-only modes for Secure Digital (SD) and other memory cards.
- Non-Volatile Memory Express (NVMe) and Peripheral Component Interconnect Express (PCIe) adapters for modern solid-state drives (SSDs).

The examiner must match the blocker to the drive interface. A mismatch requires an adapter, and each adapter in the chain is another point of failure.

### Why hardware is preferred

A hardware blocker enforces read-only behavior outside the acquisition computer. This matters because:

- The operating system cannot override it.
- Automatic mount operations cannot write to the evidence device.
- The drive may be presented with a consistent identity.
- Validation can be performed directly with a write attempt.

Software controls depend on the operating system honoring flags. See [[Software-Write-Blockers]].

### Supported drive types

Different blockers support different media:

- Hard disk drives (HDDs) using SATA, IDE, SCSI, or SAS.
- SSDs using SATA, SAS, PCIe, or NVMe.
- Removable media such as USB drives, SD cards, and CompactFlash.
- Optical media, which is naturally read-only in most drives.

Check the blocker's compatibility list. An unverified adapter must not be used on original evidence.

### Chain of custody role

The blocker is part of the acquisition environment and must be recorded. Record the model, serial number, firmware version, and validation result in the acquisition notes. [[Evidence-Collection-Documentation]] explains the wider record.

---

## Technical internals

### Command filtering

Storage commands are sent as protocol requests. A hardware blocker examines these requests:

- Read commands pass to the drive.
- Write commands are rejected or ignored.
- Destructive commands such as TRIM, Secure Erase, and sanitize should be blocked.
- Some management commands may be passed or blocked depending on firmware.

The key detail is that blocking ordinary writes is not enough. A command that tells an SSD to discard blocks can change evidence just as surely as a write. Verify that the blocker handles these commands. See [[SSD-TRIM]].

### Firmware and read-only enforcement

Read-only behavior is implemented in the blocker's firmware. Firmware may expose a physical switch or a configuration setting. Once set, the firmware presents the device as read-only to the host. Record the mode. A device that reports read-only only through a host flag is a weaker control.

### Signal integrity and performance

A blocker sits in the signal path. Poor-quality adapters can cause errors, reduced speed, or dropped connections. Symptoms include input/output errors, repeated device resets, or a device that disappears during imaging. Any error during acquisition must be recorded and may require reacquisition. See [[Acquisition-Errors]].

### Interaction with self-encrypting drives

Some modern drives encrypt data internally. Commands to unlock or decrypt may be needed before meaningful acquisition. A blocker that blocks all non-read commands may prevent those commands. Know the drive type before choosing the blocker. See [[Full-Disk-Encryption]] and [[Encrypted-Volumes]].

### Power considerations

Some blockers supply power to the drive; others pass power from the acquisition computer. Record the power source. A drive that spins up or down unexpectedly may indicate a power problem. Never hot-swap evidence devices unless the blocker and interface support it.

---

## Forensic analysis

### Observable evidence

Observable evidence includes the blocker model, firmware version, selected mode, write-test result, and hashes before and after acquisition. These facts support the claim that the original device was not changed.

### Artifacts and host logs

The acquisition computer may log the blocker as a new device with its own identifier. Record this so later analysis of the host does not confuse the blocker with the evidence device. The blocker itself does not create artifacts on the evidence device when it works correctly.

### Supported and unsupported conclusions

With a validated blocker and matching hashes, the examiner can say the acquisition process did not modify the evidence device. The examiner cannot say the device was never modified before it reached the lab. Write blocking protects the collection step only.

### Alternative explanations

A failed write test may result from a bad test drive, a wrong port, or a misconfigured host. A hash mismatch may come from a failing evidence drive that remaps blocks internally. Investigate alternatives before blaming the blocker.

### Reliability and correlation

Reliability comes from documented validation, correct interface matching, and clean hashes. Correlate the blocker record with the image hash and the acquisition log. [[Forensic-Acquisition-Verification]] covers verification in detail.

---

## Practical implementation

The following examples are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Identifying the connected device

```bash
# List block devices and their read-only status after connecting through a blocker.
lsblk -o NAME,MODEL,ROTA,RO
```

Purpose: confirm the operating system sees the device and its read-only flag. Installation: `util-linux` on Linux. Syntax: `-o` selects columns; `RO` shows read-only status. Expected output: a table with device names and a `1` or `0` for read-only. Interpretation: `1` supports the read-only claim. Errors: a missing device suggests a connection or power problem. Limitation: the kernel flag is not proof of hardware blocking.

### Validating with a controlled write attempt

```bash
# Attempt a write to a disposable test drive through the blocker.
dd if=/dev/zero of=/dev/sdc bs=512 count=1 2>&1
```

Purpose: test that writes are rejected. Installation: GNU `dd`. Privileges: elevated rights are usually required. Expected output: an error such as "operation not permitted" or "read-only file system". Interpretation: failure is the expected and desired result. Errors: success means the blocker is not protecting the device; stop the test. Limitation: use only a disposable drive. Forensic relevance: document the exact result.

### Hashing the test drive before and after

```bash
# Hash the disposable test drive after the write attempt.
sha256sum /dev/sdc
```

Purpose: confirm the test drive did not change. Expected output: a hexadecimal hash equal to the value recorded before the write attempt. Interpretation: a match confirms blocking for this device and interface. Limitation: the test validates one configuration, not all.

### Hardware validation record excerpt

```yaml
blocker_model: "illustrative hardware write blocker"
serial: "illustrative"
firmware: "illustrative"
interface_under_test: "SATA"
test_drive: "disposable"
write_attempt: "rejected"
hash_match: true
validation_utc: "illustrative"
operator: "lab operator"
```

---

## Advanced

### Building a validation matrix

Test each combination you use. A matrix records results for blocker model, firmware, interface, adapter, and drive type:

```yaml
- blocker: "model A"
  firmware: "1.0"
  adapter: "none"
  drive_type: "SATA HDD"
  result: "PASS"
- blocker: "model A"
  firmware: "1.0"
  adapter: "USB bridge"
  drive_type: "SATA SSD"
  result: "NOT TESTED"
```

Do not assume a result for an untested row. Record `NOT TESTED` honestly.

### Automation of validation logging

```python
"""
Objective: summarize write-blocker validation results from a YAML-like list.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
rows = [
    ("model A", "SATA HDD", "PASS"),
    ("model A", "SATA SSD", "NOT TESTED"),
]
for model, drive, result in rows:
    print(f"{model} / {drive} / {result}")
```

Limitations: this prints a summary only; a production tool should enforce that every used configuration has a `PASS` result.

### NVMe and modern interfaces

NVMe drives use a different command set from SATA. Verify that the blocker supports NVMe and that it blocks destructive admin commands. An adapter that works for SATA may not work for NVMe. Treat every new interface as untested until validated.

### Anti-forensic indicators

A drive that reports unexpected errors through a blocker may be failing or may have been modified. A blocker that allows a write test to succeed is unsafe. Both conditions require stopping acquisition and documenting the problem.

### Cross-source correlation

Correlate the hardware validation record with the acquisition log and the image hash. If any element is missing, the acquisition cannot be fully trusted. See [[Evidence-Preservation-Strategy]].

---

## Summary

Hardware write blockers provide strong read-only protection below the operating system. Match the blocker to the drive interface, validate write attempts on a disposable device, and record model, firmware, and results. Never assume an untested configuration is safe.

## Interface-Specific Guidance and Troubleshooting

Hardware blockers are interface-specific. A unit that works for one drive type may not work for another. This section gives practical guidance by interface and describes common troubleshooting steps.

### IDE and SATA hard disk drives

Integrated Drive Electronics (IDE) and Serial Advanced Technology Attachment (SATA) are the most common hard disk drive interfaces in older and current systems. A blocker for these interfaces usually presents the drive to a Universal Serial Bus (USB) or Serial Attached SCSI (SAS) host port. Confirm that the blocker supports the drive's transfer mode. A drive that spins but is not detected may need a different adapter or a power issue may exist. Record the power source. Do not attempt repeated hot-swap cycles on evidence; stop and check documentation.

### SAS and SCSI drives

Small Computer System Interface (SCSI) and Serial Attached SCSI (SAS) drives are common in servers. They use different connectors and command sets from SATA. A blocker must support the specific protocol. Some enterprise drives need an enclosure with proper power and cooling. A blocker that works on a desktop SATA disk tells you nothing about a SAS disk. Validate each combination on a disposable drive. Record the enclosure and backplane identifiers as part of the setup.

### USB and memory cards

USB drives and Secure Digital (SD) cards are small and easy to mishandle. A card reader with a read-only switch is convenient, but the switch must be verified with a write test. Some readers ignore the switch. Memory cards may use different bus modes; an unsupported mode can cause read errors. Use a dedicated reader for evidence and keep it separate from readers used for personal media. Label each reader with its validation date. See [[Evidence-Contamination]].

### NVMe and PCIe solid-state drives

Non-Volatile Memory Express (NVMe) drives use the Peripheral Component Interconnect Express (PCIe) bus and a different command set from SATA. Verify that the blocker explicitly supports NVMe and that it blocks destructive admin commands such as sanitize and format. A SATA adapter does not make an NVMe drive safe. Modern drives may also implement self-encryption; a blocker that blocks all management commands may prevent lawful unlock procedures. Know the drive type before choosing the blocker.

### Troubleshooting sequence

When a drive is not detected, work through a short sequence: check power, check cables, check that the blocker is in read-only mode, check the host's device list, and check the blocker's documentation for the drive model. If read errors appear during imaging, record them and consider a failing drive. Never switch to writable mode to "recover" data during acquisition; that changes the evidence. Instead, document the failure and seek a second method on a copy where possible.

### Worked validation example

A lab validates a blocker for SATA hard disk drives. A disposable drive is connected through the blocker. The write attempt is rejected and the hash is unchanged, so the configuration is marked pass. A second test with a SATA solid-state drive through a USB bridge returns a different result, so that row is marked not tested until a new validation is performed. The examiner refuses to use the untested row on evidence. This discipline is the main value of hardware blocking: it turns a general claim into a tested, recorded fact.

### Review points

Confirm that the blocker model, firmware, interface, adapter, drive type, validation result, and hashes are recorded. Confirm that destructive commands are blocked for solid-state media. Confirm that no untested combination was used. A missing record is a gap to state in the report.

## Key Terms and Guided Review

### Glossary

Backplane is the circuit board in an enclosure that connects multiple drives. It is part of the configuration for enterprise drives.

Bridge board is a hardware adapter with read-only firmware that converts between interfaces. It is a common form of hardware blocker.

CompactFlash is a removable memory card format used in older cameras and devices. It needs a compatible read-only reader.

Drive interface is the connection standard, such as SATA, SAS, USB, or NVMe. Blocker compatibility is interface-specific.

Firmware version is the software build inside the blocker. Record it because behavior can change between versions.

Hot-swap is connecting or disconnecting a device while power is on. Use it only if the blocker and interface support it.

Input/output error is a read or write failure reported by the operating system. During imaging it may indicate a failing drive or a bad connection.

NVMe is a protocol for solid-state drives over PCIe. Its command set differs from SATA and needs explicit blocker support.

Power source is the origin of power for the evidence drive, either the blocker or the host. Record it because power problems mimic detection failures.

Read-only mode is the blocker state that permits reads and rejects writes. Confirm the mode before every acquisition.

SAS is a high-performance interface common in servers. SCSI is an older command set still seen in enterprise storage.

SD card is a removable memory card. Some readers have a physical read-only switch that must be tested.

Self-encrypting drive is a device with internal encryption. Management commands may be needed for lawful access.

Signal path is the route data takes from drive to host. A blocker placed in this path sees every command.

Validation matrix is a table of tested combinations and results. Untested rows are marked as such and not used on evidence.

### Guided review questions

Question one: why does a SATA validation not cover an NVMe drive? Guidance: the command sets differ. A blocker must explicitly support NVMe and its destructive commands.

Question two: why record the power source? Guidance: power problems can cause detection failures and drive resets that look like blocker faults.

Question three: what is a validation matrix used for? Guidance: to show which combinations were tested and which were not. It prevents an untested adapter from being used on evidence.

Question four: how should read errors during imaging be treated? Guidance: record them, assess whether the drive is failing, and do not switch to writable mode to recover data.

Question five: why might a hardware blocker prevent a lawful unlock? Guidance: it may block the management commands a self-encrypting drive needs. Check compatibility before the case.

Question six: what does a successful write test on a disposable drive establish? Guidance: that this exact configuration blocked writes in that test. It does not prove all configurations are safe.

Question seven: why keep hardware and software methods distinct in the record? Guidance: they provide different strengths of control. The report must state which was used.

## Extended Hardware Validation Procedure

Hardware validation is more credible when it is methodical. This procedure expands the earlier guidance into a laboratory routine that produces a defensible record.

1. Prepare a validation table with columns for blocker model, serial number, firmware version, interface, adapter, drive type, test date, result, and operator. Create one row for each combination used in case work.

2. Obtain a disposable test drive of the same interface as the evidence. If a drive of that type is unavailable, mark the row not tested rather than substituting a different interface.

3. Inspect the blocker and record its physical state. Note the selected mode, any indicator lights, and the power connection. A photograph may help, but the written record is essential.

4. Connect the test drive through the blocker to the acquisition computer. Confirm that the computer detects a device and record the reported device name and any reported model string.

5. Hash the test drive through the blocker. Use SHA-256 and record the value with the tool version. The hash must be taken through the same path that will be used for evidence.

6. Attempt a write to the test drive. Use a small, harmless payload. The attempt must be rejected. Record the exact error text, because it may reveal whether the block came from the blocker or the operating system.

7. Re-hash the test drive and compare with the baseline. Record the result as pass only when the values match and the write failed. If either condition is not met, record fail.

8. For solid-state drives, attempt a discard operation such as TRIM. Confirm that it is rejected. If the tool cannot issue the command, record that the destructive-command test was not performed rather than marking a pass.

9. Repeat the test for each adapter in the signal path. An adapter that sits between the blocker and the drive may change behavior. Test the whole chain, not individual pieces in isolation.

10. Mark the completed row with the result and the operator's name. Keep the table with the case records. A result dated more than a few months old should be repeated, especially after a firmware change.

11. Only after a pass result, connect the evidence drive through the same blocker and port. Verify the serial number against the evidence label before any read.

12. Hash the source, acquire the image, and hash the source again. Compare all values. See [[Forensic-Acquisition-Verification]] for the comparison rules.

13. If a read error occurs, record it. Do not change the blocker mode to troubleshoot on evidence. Move the investigation to the test configuration instead.

14. After acquisition, store the image read-only and create a working copy. Analysis runs on the copy.

15. At case close, review the validation table. Every blocker configuration used in the case must have a current pass row. Any gap is stated in the report as a limitation.

This routine is deliberately conservative. Hardware blockers are trusted because they operate below the operating system, but that trust is only justified when the exact configuration has been tested. A general statement that a blocker is read-only is not enough. The record must show which unit, which firmware, which adapter, and which drive type were tested, and what happened when a write was attempted.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Serial ATA Revision 3.5a specification information](https://sata-io.org/development/specifications) — SATA-IO. Accessed 2026-11-27.
- [NVM Express specification](https://nvmexpress.org/specifications/) — NVM Express Inc. Accessed 2026-11-27.
