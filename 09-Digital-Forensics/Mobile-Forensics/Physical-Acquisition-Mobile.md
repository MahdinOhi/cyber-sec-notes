---
title: Physical Acquisition on Mobile Devices
aliases:
  - Mobile Physical Acquisition
  - Chip-Off Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Physical Acquisition on Mobile Devices

> [!info]+ Key idea
>
> Physical acquisition targets the raw storage of a mobile device through a debug interface or by removing the memory chip. On modern devices, hardware encryption usually turns the result into ciphertext, so physical acquisition is now a specialized method with narrow forensic value.

Physical acquisition was once the gold standard of mobile forensics. It could return a bit-for-bit copy of storage and recover deleted data. Hardware encryption changed that. This note explains the methods, the barriers, and the way to report a physical result honestly. Adjacent methods are in [[Logical-Acquisition-Mobile]] and [[File-System-Acquisition-Mobile]].

## Fundamentals

### Definition and Purpose

Physical acquisition is the process of copying raw storage bytes from a device. The result may be a raw image that preserves block structure and unallocated space. The copy may come from a supported debug interface or from the storage chip itself.

The purpose is to recover data that file based methods miss. Deleted records, file system metadata, and hidden partitions may exist in raw storage. On older devices, this goal was often achievable.

### Why Physical Acquisition Declined

Three changes reduced its value.

1. Full disk and file-based encryption protect user data.
2. Storage controllers hide physical locations through wear leveling.
3. Storage chips may be paired with keys held in the processor.

A raw image of an encrypted device is a collection of random looking bytes. It may support a statement that storage was copied. It does not reveal user content.

### Key Terms

- JTAG is a debug interface used to access processor and memory on some devices.
- Chip-off is the removal of a storage package for reading in an external programmer.
- In-system programming reads a chip while it remains soldered on the board.
- BootROM access uses a low-level boot interface on some hardware.
- Raw image is a file containing storage bytes in address order.
- Ciphertext is encrypted data that cannot be interpreted without keys.
- Paired key is a key bound to a specific device or chip.

### Method Overview

| Method | Invasiveness | Modern success | Main barrier |
|---|---|---|---|
| Debug interface | Low to medium | Limited | Locked interfaces and encryption |
| BootROM method | Medium | Device specific | Hardware generation |
| In-system programming | High | Rare | Board complexity and pairing |
| Chip-off | Destructive | Rare on current devices | Encryption and pairing |

## Technical Internals

### Debug Interface Acquisition

Some devices expose a low-level debug interface. A specialized tool can use it to read storage. This may return a raw image without changing the file system. Access often requires a specific hardware generation and a supported bootloader state.

A tool that requires an unlocked bootloader is not suitable for evidence, because unlocking normally wipes user data. The examiner uses a lab device for such work.

### BootROM Methods

BootROM code is immutable and starts the boot chain. Some hardware generations have a known BootROM path that allows a diagnostic mode. A tool can use that mode to read memory or storage. Apple devices with older A-series chips are common examples in historical practice.

These methods are device specific. A method that works for one model may fail for another. They must be validated on equivalent hardware. They do not defeat encryption on current devices.

### Chip-Off and In-System Programming

Chip-off removes the storage package from the circuit board and reads it in a programmer. In-system programming uses probes on the board. Both are physically invasive. Chip-off destroys the original device as a working unit.

On modern phones, the storage may be paired with a key held elsewhere. Reading the chip in a generic programmer returns encrypted bytes. The controller mapping may also be needed to reconstruct a file system. Without the device, these methods may fail completely.

### What a Raw Image Contains

A raw image contains bytes at each logical address. It may include partition tables, boot code, file system metadata, and user data. On an encrypted device, the user data area is ciphertext. Boot regions may remain readable because they are not protected by the same keys.

The examiner can hash the raw image. A matching hash supports integrity of the copy. It does not show that the content was collected correctly or that it is interpretable.

### Flash Translation and Wear Leveling

Flash storage does not map logical addresses to fixed physical cells. The controller translates addresses and moves data for wear leveling. A raw read of the memory chips may not match the logical image the operating system saw. The controller's mapping data may be required.

This is another reason physical recovery on flash storage is less reliable than on magnetic disks. A carved file from a raw dump may lack context.

## Forensic Analysis

### Observable Evidence

Physical evidence includes partition boundaries, boot regions, encrypted user data, and file system remnants where encryption is absent. Each has a limit.

A partition table shows layout. A boot region shows installed boot code. Encrypted user data shows that encryption was enabled. It does not reveal content.

### Interpretation of Ciphertext

Ciphertext is not evidence of a specific message. It is evidence that bytes were stored. An examiner may report that the user data region was encrypted and unreadable. The examiner does not speculate about its contents.

A tool that claims to decrypt a physical image must document where the keys came from. Lawful access to keys is required. The vault does not provide instructions for bypassing device security.

### Supported and Unsupported Conclusions

A raw image supports the conclusion that storage bytes were copied. It does not prove that a file existed. A boot region supports a conclusion about installed boot code. It does not prove which slot was active without boot control metadata.

### Reliability and Correlation

A raw image hash is strong for integrity. File system metadata from a decrypted region is structural. Ciphertext has no interpretive value without keys.

## Practical Implementation

### Lab Environment

Use a synthetic raw image created for training. The examples below do not contact a device.

### Example: Recording Image Properties

```bash
#!/usr/bin/env bash
# Synthetic raw image only.
set -euo pipefail

img="$HOME/mobile-lab/physical/synthetic.img"
out="$HOME/mobile-lab/physical/derived"
mkdir -p "$out"

sha256sum "$img" > "$out/image-hash.sha256"
stat -c '%s' "$img" > "$out/image-size.txt"
cat "$out/image-size.txt" "$out/image-hash.sha256"
```

Purpose: the script records size and hash of a synthetic image. Syntax: `sha256sum` computes a digest and `stat` reports size. Privileges: none. Expected output: a size and a digest. Interpretation: these values support integrity only. Errors: a missing file stops the script. Limitations: the synthetic image has no partitions or encryption.

Validation status: NOT_TESTED.

### Example: Measuring Byte Distribution

```python
from collections import Counter
from pathlib import Path

image = Path.home() / "mobile-lab" / "physical" / "synthetic.img"
sample = image.read_bytes()[:65536]
counts = Counter(sample)
top = counts.most_common(5)
print(f"Distinct byte values: {len(counts)}")
print(f"Most common: {[(hex(value), count) for value, count in top]}")
```

Objective: the script reports byte diversity in a synthetic sample. Expected output is a count and common values. Interpretation: a uniform distribution may suggest ciphertext but does not prove it. Compressed data can look similar. Limitations: the sample may not be representative. The code does not perform a statistical test.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Damaged Devices

Physical methods may be considered for a damaged device when interfaces fail. The risk of destroying the only copy is high. The examiner performs a risk assessment and uses a laboratory with the right equipment. Authorization must cover destructive methods.

### Research and Validation

Research on physical methods uses public challenge images and disposable devices. Verify dataset licences. Do not use real private data. Record hardware revisions because methods depend on them.

### Limits to State

- The image may contain ciphertext with no interpretive value.
- The method may be destructive and must be authorized.
- Controller mapping may be required to reconstruct logical data.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development of Physical Acquisition

Early mobile physical acquisition worked well. Feature phones stored data in flash memory without strong encryption. A tool could read the whole chip through a cable or a debug interface. Deleted records were often recoverable.

Smartphones initially kept this possibility. Early Android and iOS devices could be imaged through bootROM or debug methods. A raw image contained a file system that tools could parse. This period produced many of the techniques still described in older literature.

Encryption ended that era. Full disk encryption and later per-file encryption meant a raw copy contained ciphertext. Hardware keys were never exposed to the operating system. A raw image remained useful for partition layout and boot code but not for user content.

NIST SP 800-101 Revision 1 from May 2014 describes physical acquisition as a normal option. It remains the published NIST guide. An examiner must supplement it with current device knowledge and state its limits.

### Debug Interface Methods

A debug interface provides low-level access to processor memory and storage. JTAG is one such interface. A tool connects to test points or a connector and reads memory. The method requires hardware knowledge and a supported device.

Some devices expose a diagnostic mode through a boot interface. A tool can enter that mode and read storage. Access may require a specific hardware generation. The method is device specific. A method validated on one model may fail on another.

An examiner does not use a method that requires unlocking the bootloader on evidence. Unlocking normally wipes user data. The method belongs in a lab.

### BootROM Methods

BootROM code is the first verified stage of boot. On some hardware generations, a known weakness allows a diagnostic path. A tool can use that path to read memory or storage. Older Apple A-series devices are common examples in historical practice.

Each hardware generation has its own rules. A method may be closed in a later silicon revision. An examiner records the exact hardware model. Validation on equivalent hardware is required.

BootROM methods do not defeat encryption on current devices. They may allow a raw copy, but the copy remains encrypted. The forensic value is therefore limited.

### Chip-Off and In-System Programming

Chip-off removes the storage package from the board. It is destructive to the device as a working unit. In-system programming uses probes while the chip remains soldered. Both require specialist equipment and a controlled laboratory.

Modern storage may be paired with the processor. A key held elsewhere encrypts the data on the chip. A generic programmer reads ciphertext. The controller mapping may also be needed to reconstruct logical addresses. Without the device, the data may be unrecoverable.

A destructive method requires explicit authorization and a risk assessment. The examiner considers whether another method can answer the question first. Preserving the original device takes priority.

### Flash Translation Revisited

Flash storage uses a translation layer. Logical addresses move across physical pages because of wear leveling. A raw read of the memory does not match the logical view. The controller may hold mapping metadata that is not on the chip in a simple form.

This limits the value of a raw dump. A carved file from raw NAND may have no path or timestamp context. A file system parser expects a logical image. An examiner cannot assume a raw dump can be mounted.

### Ciphertext Interpretation

An encrypted raw image is not empty. It contains partition tables, boot regions, and encrypted user data. The examiner can hash it. The hash supports integrity of the copy. The encrypted user region has no interpretive value without keys.

A tool that claims to decrypt a raw image must document the key source. Lawful access is required. The vault does not provide instructions for defeating device security. An examiner reports the limit when keys are unavailable.

### Validation and Reporting

Validate a physical method on a disposable device with known content. Confirm that the raw image is complete and that the hash is stable. Confirm what the tool can read. Record the hardware revision and tool version.

A report should name the method, the hardware, the tool and version, the authorization, and the result. An encrypted image should be reported as encrypted, not as an empty acquisition.

### When Physical Acquisition Is Still Useful

A physical method may still help in narrow cases. An older device without strong encryption can yield a full image. A damaged device with a working storage chip may be read when interfaces fail. Boot and partition regions may be readable even when user data is not.

The examiner asks three questions before proceeding. Can another method answer the question? Will the method destroy the original? Is the expected result interpretable? A no answer to the third question usually ends the discussion.

### Handling a Damaged Device

A damaged phone may have water or impact damage. Powering it on can cause further loss. A physical method may be considered. The risk is high. The examiner works with a specialist laboratory and records every step.

Documentation is especially important. Photograph the device before any intervention. Record the condition, the identifier, and the storage location. A destructive procedure must be authorized in writing.

### Research and Datasets

Research into physical methods uses public challenge images and disposable devices. Verify dataset licences before use. NIST CFReDS and Digital Corpora are useful starting points. Do not use real private data in a training exercise.

A method that works on a research image may fail on a production device. Research results are hypotheses until validated on equivalent hardware.

### Common Student Errors

The first error is assuming that a raw image always contains a readable file system. Encryption and controller mapping prevent that. The second error is treating a hash of ciphertext as proof of content integrity beyond the copy. The third error is attempting chip-off without authorization.

A fourth error is using a physical method when a logical method would answer the question. The least invasive method that answers the question is preferred.

### Documentation Template

A careful record reads as follows. "Method: boot diagnostic raw read. Hardware revision recorded from the device label. Tool and version recorded. Image hash recorded before analysis. User data region encrypted and not interpreted. Authorization reference recorded. Original device preserved in storage. Coverage limit: no user content recovered." This is honest and repeatable.

### Boot Regions and Partition Layout

A raw image may expose the partition table even when user data is encrypted. GPT entries show names and boundaries. Boot regions may contain code that is not protected by the same keys. These areas can establish the device layout and the installed boot components.

A partition table is structural evidence. It shows how storage was organized at the time of the copy. It does not show which slot was active. Boot control metadata is needed for that. A/B slot devices may hold two boot regions with different build versions.

An examiner can hash each readable region separately. A region hash identifies the bytes. It does not prove that the region was used at a particular time.

### Deleted Data Reality

The old promise of physical acquisition was deleted file recovery. Flash storage makes that promise unreliable. TRIM and garbage collection erase data quickly. The controller hides physical locations. A carved file from unallocated space may be partial or stale.

A recovered file supports the conclusion that matching bytes existed in the image. It does not show when the file was created or deleted. The examiner reports the recovery method and its uncertainty.

### Alternative Explanations for Empty Results

A raw image with no readable user data may mean encryption. It may also mean a failed read, a wrong controller mapping, or a damaged storage region. The examiner checks the tool log and the hardware state before concluding encryption.

A boot region that appears intact while user data does not is consistent with encryption. A completely unreadable image may indicate a tool failure. These are different findings.

### Scope Note

This note covers physical acquisition. Logical and file system methods are in [[Logical-Acquisition-Mobile]] and [[File-System-Acquisition-Mobile]]. Encryption concepts are in [[Encryption-Mobile]]. Use those notes for background rather than repeating them.

### Final Review

Ask five questions of every physical acquisition. What interface was used? Was the method destructive and authorized? Was the image complete? Which regions were interpretable? What keys were available? A raw image without those answers is a collection of bytes with limited meaning.

### Detailed Method Comparison

| Method | Interface | Destructive | Typical result on modern device |
|---|---|---|---|
| JTAG style debug | Test points or connector | No | Often blocked or encrypted |
| Boot diagnostic | Boot interface | No | Raw image with encrypted data |
| ISP | Probes on board | Possibly | Raw chips with mapping issues |
| Chip-off | Package removal | Yes | Ciphertext without paired key |

The table is a vocabulary, not a decision guide. A method must be validated on equivalent hardware. The examiner records why a method was chosen and what it returned.

### Evidence Handling for Raw Images

A raw image is large. Store it on a verified medium with a hash manifest. Create a working copy for analysis. Do not run file system tools against the original image. Some tools write to their input during recovery.

Record the image format. A raw file and a sparse file have different hashes. A segmented image may need reassembly. The reassembly is a derived process and must be documented.

### Closing Reflection

Physical acquisition is no longer the default path. It is a specialist method with a narrow result. An examiner who reports an encrypted raw image as an empty acquisition has misunderstood the evidence. An encrypted image is evidence of encryption, and that is a valid finding.

### Encryption Footer and Metadata

Some encryption schemes place metadata at the end of a partition. An encryption footer may describe the state of the encrypted volume. Its presence supports the conclusion that encryption was configured. It does not provide the key.

An examiner can record the footer location and size if documented by the platform. Do not invent offsets. Use current documentation and validate on a synthetic image. A guessed offset can produce a false structure.

### Cross-Source Value of a Raw Image

Even an encrypted raw image may corroborate other sources. Its partition layout can confirm the device model. Its boot region can confirm a build version. Its hash can tie a working copy to the collection. These are narrow but useful findings.

A raw image cannot confirm the content of a message or photograph without keys. The examiner uses a backup or logical extraction for content. Each source stays in its own section of the report.

### Final Review Questions

Which interface was used? Was the method destructive and authorized? Was the image complete? Which regions were interpretable? What keys were available? A raw image without those answers is a set of bytes with limited meaning.

### Closing Reflection

A physical acquisition is a specialist method. It is chosen when other methods cannot answer the question. An encrypted result is a valid finding about encryption, not a failed acquisition.

### Additional Practice Note

A student should not repeat a physical method on evidence after a failed attempt without a new risk assessment. Each intervention adds risk. The case record should show why the first attempt failed and what the second attempt changes.

## Case Study: An Encrypted Raw Image

A laboratory reads the storage of a synthetic device through a diagnostic interface. The result is a raw image. A partition parser finds a partition table and a boot region. The user data region contains bytes with no recognizable structure.

The observations are the image hash, the partition entries, the readable boot region, and the unstructured user region. The interpretation is that the image contains partition metadata and boot code. The user data region is consistent with encryption. The assumption that the user data is empty is not supported.

The examiner checks the device model against current documentation. The model uses hardware backed encryption. No lawful key is available. The report states that user content was not recovered from the raw image and that a logical source was requested instead.

Alternative explanations for the unstructured region include a tool read error and a damaged controller. The examiner checks the tool log and confirms a complete read. The encryption explanation is then supported by the documentation.

This case shows that an encrypted image is a finding. It is not a failure hidden by a nice-looking hash.

### Review Questions

Why has physical acquisition declined? What does a raw image contain on an encrypted device? Why does wear leveling limit raw analysis? When is chip-off appropriate? What must be documented for a destructive method? Answering these questions confirms the boundaries of the method.

A student who can answer them will choose a physical method only when it can answer the question. That is the discipline this note builds.

### Final Note on Tool Confidence

A physical tool reports success when it produces bytes. It does not report interpretability. The examiner checks the image structure separately. A tool log that says read complete is not a finding about content.

### Final Note on Reporting

Write the result in one short paragraph. Name the method, the hash, the readable regions, and the key limit. A reader should not have to infer whether user data was recovered. If it was not, say so plainly.

### Closing Note on Preservation

A destructive method consumes the possibility of another method. Ask whether the question can be answered another way. If it can, do not use the destructive method. If it cannot, document the authorization and the risk assessment before the first intervention.

### Closing Note on Results

An encrypted raw image is still evidence of layout and encryption. Report those facts. Do not report that nothing was found. The distinction shows that the examiner understood the method.

### Final Note on Interpretation

The tool that produced the image is not the tool that interprets it. A raw file requires a parser that understands the partition layout. A parser that reports no file system may be unsupported. Check the documentation before concluding that the image is empty.

### Final Note on Authorization

A destructive method without written authorization is not a forensic examination. It is damage to evidence. Record the authorization reference in the case file before any intervention. A reader should see that the risk was considered and approved.

### Final Note

A physical image is a collection method. It is not a conclusion about content. State only what was read.

### Final Reminder

Record the authorization reference in the case file. A reader should see it before the method description.

## Summary

Physical acquisition copies raw storage but rarely reveals user data on modern devices. Encryption, secure boot, and chip pairing are strong barriers. An examiner uses it only with clear authorization and reports the limits of ciphertext.

## References

- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [DFRWS](https://www.dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
